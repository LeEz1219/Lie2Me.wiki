# 01 · Lie2Me source code deep dive

This guide follows v0.1.2 from the first click to the last exported cue. Start with the two traces below to understand ownership. Use the [function reference](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#function-reference) for the implementation of a particular routine. The design rationale here is inferred from the code, tests and observable failure modes. It does not claim a historical design decision when no record exists.

[Entry points](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#two-ways-into-one-analysis-engine) · [Timing](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#time-buffering-and-recovery) · [Updating models](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#how-model-updates-work) · [Inference](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#inference-feedback-and-persistence) · [Build](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#build-and-verification-entry-points) · [Function reference](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#function-reference)

## Two ways into one analysis engine

```mermaid
flowchart TD
    GUI["Local HTML and JavaScript"] --> Host["GTK + WebKitGTK or Qt WebEngine"]
    Host --> App["DesktopApp.action"]
    App --> Manager["ModelManager.configure"]
    Manager --> Config["Session options and model paths"]
    CLI["CLI arguments"] --> Config
    Config --> Session["Session.run"]
    Session --> Feed["File or live stream"]
    Feed --> Video["Timed RGB frames"]
    Feed --> PCM["Mono PCM blocks"]
    Video --> Tracking["Face, pose and expression"]
    Tracking --> Measurements["Statistics and events"]
    Tracking --> Mouth["Visual speech"]
    Video --> Mouth
    PCM --> Gate["Activity and speech windows"]
    Gate --> ASR["Whisper"]
    Gate --> Measurements
    ASR --> Captions["Caption revisions"]
    Mouth --> Captions
    Measurements --> Practice["Optional reference comparison"]
    Measurements --> Meter["Optional live change meter"]
    Practice --> Snapshot["Report snapshot"]
    Captions --> Snapshot
    Measurements --> Snapshot
    Snapshot --> Export["HTML, CSV, JSON and SRT"]
```

**Trace A. Opening a file.** [mainLoop](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp) determines whether the invocation needs a GUI, resolves resource and profile roots, parses arguments and selects the console, camera diagnostic or desktop path. The desktop sets up an installed local page. Its [init](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js) request returns model readiness, graphics inventory, devices, report location, saved preferences and optional file metadata. In a smoke test it substitutes empty input lists so the test can run without accessing a camera.

1. In the page, the Open file handler requests `file`. The host presents a native file picker. Only its selection is passed to [DesktopApp](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp). A JSON field supplied by page code cannot choose a filesystem path. The host probes first and remembers the path only after a successful probe.
2. The user selects tracks and clicks Start. JavaScript disables overlapping requests and submits the mode, tracks and analysis options. A second guard in C++ prevents a still-running session from being replaced.
3. [ModelManager::configure](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp) reads the saved processor and intersects the requested models with ready, enabled tracks. A per-track root lets a repaired audio pack coexist with an unchanged visual pack. Disabling vision also removes FMAE because the classifier needs a localized face.
4. The host constructs a [Session](https://github.com/LeEz1219/Lie2Me/blob/main/include/session.hpp), owns it by shared pointer and starts a joining thread. The page polls snapshots. Large media and model buffers never cross the bridge as JSON. A resized preview and drawing data can cross when requested.
5. At end of input, the pipeline flushes trailing samples, closes channels, joins workers and considers file recovery. A finished snapshot permits export. A new session clears the prior export-folder action. Saving an export before starting again preserves the old history.

**Trace B. A recording with both audio and visual speech.** Follow one decoded frame through [media.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp). Its RGB data, duration and source timestamp live together. The preview, tracker and mouth pipeline can hold a shared immutable image. The tracking worker computes landmarks, optionally schedules expression work, then sends a time-matched mark to visual speech. Mouth preprocessing can receive an image before its tracking mark arrives. It must either match the mark, use an allowed alternative or reject the interval. Feeding an arbitrary later face into an earlier crop would contaminate every subsequent decoder step.

The audio input follows its own timestamps through [SpeechWindows](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp). A speech interval can have a draft and later a final transcript. Visual speech estimates English directly from mouth images. It receives neither the soundtrack nor Whisper's vocabulary choices. Agreement is therefore useful for inspection but gives no statistical independence guarantee. Both tracks can be wrong about the same name.

### Why the two window hosts share a dispatcher

The application's trusted interface is small. The [GTK host](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp) passes serialized work to a worker and delivers replies on the main loop. The [Qt host](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp) wraps a single-worker pool behind a WebChannel promise. Local navigation, native file selection and UI thread ownership belong to the host. Model, session and profile rules belong to the shared dispatcher. This prevents different button semantics on each OS. See the [GLib main-loop documentation](https://docs.gtk.org/glib/func.idle_add.html) and [Qt WebChannel asynchronous return handling](https://doc.qt.io/qt-6/qwebchannel.html).

| Request family | Effect and guard |
| --- | --- |
| `init`, `devices`, `refs`, `poll` | Get initial state, refresh available inputs, inspect saved example counts or read the live snapshot. Polling before start yields idle state. |
| `theme`, `layout`, `processor` | Validate a single setting and preserve the others. Changing processor requires an idle analysis and model manager. |
| `modelStatus`, `modelAction`, `modelToggle`, `modelCancel` | Read status or request one validated change. The manager serializes install jobs. The desktop allows status reads during a session. |
| `file`, `start`, `reset`, `stop` | Select an input, create a session, discard a completed view or request cooperative shutdown. Reset joins the old runner. |
| `paint`, `captions`, `note` | Control preview delivery, page through one source in batches of at most 60, or add trimmed, bounded text at the current clock. |
| `game`, `calibrate` | Enable or remove the in-memory meter, or start a new baseline for a running meter. |
| `freeze`, `save`, `erase` | Freeze valid features, attach known labels and persist them, or clear the profile outside a running session. Save restores the held example on failure. |
| `export`, `show` | Write a completed report, then open only its known directory. |

### Callbacks and state ownership

The functions in [app.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js) also register short, anonymous event handlers. The file, refresh, audio and video checkboxes re-evaluate the available input modes. Theme changes reapply the palette and waveform. Mesh toggles redraw the last overlay. Start, stop and reset manage pending UI state in addition to native commands. Export remembers a native output directory. The note, freeze and erase dialogs validate form input and dispatch on confirmation. Model polling and layout drag handlers are enclosed in their respective setup functions, so their timers, drag state and unsaved edits do not share global session state.

The desktop owns the active session and reference store. Inference workers own model instances. The session mutex protects updates read together by a snapshot. Queue mutexes govern the handoff of work. In particular, saving a practice example copies the held input and unlocks the session while the reference store writes the file. If this write fails, the held example is restored for another attempt. These details matter when extending a callback to do slow work.

## Time, buffering and recovery

[FFmpeg's send and receive API](https://ffmpeg.org/doxygen/8.0/group__lavc__encdec.html) separates input packets from output frames. One packet need not yield one frame. The decoder handles buffering and draining, turns presentation times into a local time axis, converts images and resamples audio. File input can be replayed. A live device cannot reproduce an observation already lost. That difference determines queue behavior.

| Channel | Capacity and policy | Consequence |
| --- | --- | --- |
| Tracking images | Three nominal slots. A nonblocking producer may admit up to two extra images while the incoming and oldest waiting timestamps differ by 0–140 ms. | A short inference stall can recover without replay. A long stall cannot grow storage without bound. |
| Recognition windows | Eight pending requests. The sender selects the waiting policy. | Audio work has its own budget, separate from the frame queue. |
| Practice matching | One request with replacement. Ordinary comparisons are scheduled about once per source second. | An obsolete queued window may be replaced by the newest one. This is appropriate for live feedback, not counting all windows. |

For the frame queue, let `n` be occupancy under its lock. Admission beyond three requires `n − 3 < 2`. An admitted item raises occupancy by one. Starting empty, induction gives `n ≤ 5` after every enqueue or dequeue. This bound applies to that queue alone. Frames being decoded, displayed, cropped or evaluated, plus the model and growing report history, also use memory. Queue capacity alone is insufficient to estimate process RAM.

[Session::Impl::veto](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp) records a conflict time when multiple subjects invalidate a visual interval. A conflicting visual cue that was already visible can be removed, its history marked withdrawn and a final interval counted as skipped. Pollers need a revision number because the list may shrink. Counting rows delivered to the UI would overstate retained captions.

The recovery pass is conditional. Fast, live, stopped, explicitly unrepaired and errored sessions bypass it. A dropped item or a caption with limited tracking can trigger replay. A second, fast session suppresses preview, game feedback, practice comparison and recursive repair. The original records remain until the candidate passes frame count, audio duration (25 ms tolerance), model readiness, error and drop checks. A canceled or incomplete recovery leaves the first pass in place. Full coverage means the engine processed the observations, without establishing that every label was correct.

## How model updates work

Read [the manifest](https://github.com/LeEz1219/Lie2Me/blob/main/models.tsv), [catalogue expansion](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp), [manager](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp), [transfer implementation](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_transfer.cpp) and [model panel](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js) together. Updating is a transaction across a slow network, large binary files and a small local selection file. Exposing half of a new tokenizer beside old weights would make a model look installed while changing what its IDs mean.

### The three records to distinguish

* The pinned baseline comes from tab-separated fields for group, relative name, exact size, SHA-256 and recovery source. CMake embeds the catalogue at build time. A text editor changing a deployed TSV cannot silently redirect the running binary.
* The installed selection lives in the profile's `models.json`. It can select an owned subdirectory of `model-packs/`. A group can be enabled, disabled, incomplete, or running a different verified revision. The theme, layout and processor live separately in `settings.json`.
* An offer is candidate metadata from an explicit update check. It is applied only after an install job succeeds. A failed publisher lookup and a broken local file require different remedies.

| Track | Evidence for offering a change | Compatibility requirement |
| --- | --- | --- |
| Vision | Google object generations and metadata for supported task files | Only known files can change. The manager also needs the compatible lightweight expression asset. |
| FMAE | A changed published checkpoint digest, valid repository revision, timestamp and expected source size | Only the supported tensor inventory and byte layout can be converted. A changed README is insufficient. |
| Whisper | A changed model digest plus compatible companion records | Tokenizer, vocabulary and configuration checks keep the pinned model family together. A revision record is generated locally when needed. |
| Visual speech | A changed supported encoder artifact | The encoder, token table, visual preprocessing and attention decoder must remain compatible. An arbitrary ONNX file with a matching extension is insufficient. |

### One install from request to commit

1. The panel requests `modelAction` with an ID and operation. The C++ manager checks its own track state. Missing assets imply Install, partial assets imply Repair, changed or legacy packs imply Update and a ready, unchanged pack permits Reinstall. An explicit check uses an empty ID. Buttons cannot bypass these conditions.
2. The manager copies the track state for a stop-aware worker. The UI continues to poll a job record containing progress and a message. Concurrent changes are rejected. A check verifies local files, then fetches size-limited metadata. Incompatible publisher layouts can require a new app version.
3. A unique staging directory isolates writes. The installer checks disk space and prefers verified application or installed files where possible. An intact bundled FMAE model can be tested directly to avoid another 1.21 GB copy. Repair of a damaged update can return to the pinned release.
4. [The transfer routine](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_transfer.cpp) starts system curl with an argument vector, disables user curl configuration, restricts the protocols to HTTPS, bounds redirects and time, and counts received bytes itself. Metadata requests are bounded at 512 KiB. Ranged downloads also have a byte cap in case the server ignores Range. Cancellation is checked during copies and between phases. A child exit, short read or verification failure cannot establish a ready model.
5. Ordinary assets are checked against expected size and digest. Google generation metadata can include a provider MD5 value. The manager records an installation SHA-256 when required. A locally computed digest detects later changes but cannot independently authenticate the initial publisher. Transport, publisher metadata and local integrity checks have different roles.
6. FMAE requires a verified training checkpoint and a narrowly defined [tensor extractor](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp). The output is a separate file with a separate digest. The [attention converter](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp) uses the verified inclusive range 708,836,480–969,252,067 of its source, exactly 260,415,588 bytes. Neither path executes a downloaded Python pickle.
7. After the copy phase, the manager exercises the candidate through its model-specific test, using the profile processor where appropriate. This is a compatibility check. A model that loads can still regress on a particular population, language or camera.
8. A final cancellation check precedes selection. The worker writes the new selection, marks an owned staging directory for retention, retires obsolete owned files and publishes the new state. An exception before selection leaves the old choice intact and ordinary scope cleanup removes uncommitted staging. A hard power loss can leave orphaned files. There is no distributed transaction or multi-instance locking guarantee.

For example, suppose a Whisper download fails after the tokenizer arrived. Verify that the previous profile still resolves the same model root, the partial directory is not selected, the job reports a failure and a second attempt can start. [test_models.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp) uses injected metadata and transfers to exercise failures without relying on a live publisher. A real download additionally tests DNS, TLS, quotas and server behavior.

### Extending the catalogue

Changing a checkpoint is an interface change until proven otherwise. Check provenance and terms, tensor shapes, names, normalization, vocabulary, output semantics and hardware requirements. Update the manifest and metadata constraints together. Add a positive fixture, a digest mismatch, a truncated input, a cancellation, an incompatible revision and a failed activation test. Inspect a fresh profile and an upgraded profile separately. A new source digest alone cannot show that a change improves recognition.

## Inference, feedback and persistence

* [Vision](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp) owns the MediaPipe handles, evaluates face and pose and converts results into geometry and events. [mp_abi.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/mp_abi.hpp) declares external create, detect, release-result, close, image and error functions. It is a versioned binary interface. Replacing a shared library without checking these declarations risks misinterpreting memory. Reuse of a face handle also requires respecting video timestamps.
* [Expression](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp) prepares aligned face inputs. FMAE may run asynchronously in real time. A reset invalidates work from a prior face. The lightweight model remains available when the larger path is unavailable. A seven-class softmax describes relative output scores within the trained vocabulary.
* [Processor policy](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp) persists a class. FMAE Automatic tries discrete then integrated then CPU. An explicit class cannot silently cross to the other GPU class. CPU is the final fallback for a usable model. Apple Metal devices are classified as integrated. Whisper independently checks whether CUDA or Apple's MPS supports the requested class and precision. Its first failed GPU decoding window can retry on CPU. Inspect the report fields `processor_preference`, `expression_processor`, `expression_device_name` and `audio_device` together.
* [Visual decoding](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp) tracks blank and nonblank CTC path mass. Adjacent repeated tokens may collapse, whereas an intervening blank can produce a second symbol. A beam approximation limits candidate growth. Joint decoding adds information from encoder states and a learned sequence decoder. See [visual speech](https://github.com/LeEz1219/Lie2Me/wiki/VISUAL-SPEECH) for interfaces and failure cases.
* [The change meter](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp) tracks lip press, brow lowering, head turn, hand motion, torso motion, blink and pitch when supported. It samples a baseline at 0.2-second steps of usable observation time. Fast smoothing, background adaptation and the frozen baseline serve different purposes. The displayed rank uses normalized departures and a deadband. A change in camera angle, lighting or activity can cause a real change in the measured signal.
* [Practice](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp) groups examples by available feature keys and known labels. It scales coordinates using the training fold, includes cutoff ties around five neighbors, and excludes an entire original session during validation. Saving more examples from the same recording cannot create more independent sessions. Live feedback and profile status have distinct gates. See [the reference specification](https://github.com/LeEz1219/Lie2Me/wiki/REFERENCE).
* [Stats](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp) separately aggregates per-frame observations, block measurements and time windows. [Export](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp) builds printable and machine-readable derivatives without saving the raw streams. The temporary live meter is omitted. Notes, transcript text and labels can still be sensitive. Keep profiles separate.

## Build and verification entry points

[setup.sh](https://github.com/LeEz1219/Lie2Me/blob/main/setup.sh) implements `usage`, `die`, `verify` and `cleanup`. It checks the manifest first, downloads only missing assets, converts special checkpoints and publishes a verified temporary file by same-directory hard link. A mismatched existing file is left alone. [build.sh](https://github.com/LeEz1219/Lie2Me/blob/main/build.sh) configures CMake and installs local binaries. [run.sh](https://github.com/LeEz1219/Lie2Me/blob/main/run.sh) sets process defaults and hands off to the executable. [verify.sh](https://github.com/LeEz1219/Lie2Me/blob/main/verify.sh) checks assets and version consistency, runs CTest and exercises synthetic audio. Its desktop option uses a temporary profile.

[stage_runtime](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/stage.sh) assembles a checked Ubuntu tree using an explicit model list. [The Debian builder](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-deb.sh) adds package metadata and a native entry. [The archive builder](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-archive.sh) also includes sources and tests. These packaging scripts can include large and restricted assets. Keep the public source repository separate from a package intended for an authorized user. [native.cmake](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/native.cmake) stages the alternative desktop and app assets on Windows and macOS.

The [Windows triplet](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/windows-release/triplets/x64-windows.cmake) limits the optional fast path to release dependencies. Its [FFmpeg port](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/windows-release/ports/ffmpeg/portfile.cmake) verifies a pinned archive, stages the shared libraries, headers and tools and carries the accompanying license. This avoids having to compile the full media stack in two configurations for one release executable. A change here needs a fresh capture and packaging test.

## Function reference

Each row links to named definitions in the project's implementation files, including constructors, destructors, overloads, local named helpers, test drivers and the JavaScript controllers. Read adjacent symbols in source order. A row groups helpers that enforce one contract. Inline anonymous callbacks are discussed with their registering routine or the command table. Imported C declarations, compiler-generated members and third-party code under `vendor/` belong to their respective library interfaces. The links target this revision's line numbers.

The index covers 692 named definitions in 62 files. A name can occur in multiple rows because of overloads, alternate platform implementations and class scope. Use the links below to jump to a subsystem, or use your browser's Find command for an exact symbol.

| To investigate | Start here | Follow through to |
| --- | --- | --- |
| A processor choice that falls back | [Selector](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#uiappjs) and [policy](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#includeprocessorhpp) | [Expression device](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcfmaecpp), [audio runtime](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcaudiocpp), [routing tests](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#teststest_fmaecpp) |
| A failed download or a stale model | [Model panel](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#uimodelsjs) and [manager](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcmodel_managercpp) | [Catalogue](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcmodel_catalogcpp), [transfer](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcmodel_transfercpp), [failure tests](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#teststest_modelscpp) |
| A gap in captions | [Session](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcsessioncpp) and [media decoding](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcmediacpp) | [Audio windows](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcaudiocpp), [lip crops](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srclipscpp), [visual search](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcvisual_decodercpp) |
| An unexpected reading or report | [Tracking](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcvisioncpp) and [meter](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcgamecpp) | [Practice](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcreferencecpp), [statistics](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcstatscpp), [export](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcexportcpp) |
| A platform-specific issue | [Shared dispatcher](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#includedesktop_apphpp) | [GTK](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcdesktopcpp), [Qt](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#srcdesktop_qtcpp), [native staging](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive#packagingbuild-nativepy) |

### [src/attention_weights.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Converter::number`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L28), [`Converter::name`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L32), [`Converter::tensor`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L37) | The converter reads numeric fields, names and tensors from an expected sequence. A malformed shape or offset must fail before unrelated bytes can become weights. |
| [`Converter::append`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L55), [`Converter::linear`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L78), [`Converter::norm`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L105), [`Converter::positions`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L113) | Append values, project linear layers, normalize and generate positional data in the CTranslate2 model layout. A standalone decoder needs neither training state nor evaluation of Python objects. |
| [`Converter::Converter`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L128), [`Converter::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L134), [`convert`](https://github.com/LeEz1219/Lie2Me/blob/main/src/attention_weights.cpp#L168) | Bind streams and convert the pinned checkpoint slice in order. This keeps inference files small and makes a converted copy independently verifiable. |

### [src/audio.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`rounded`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L38), [`pitch`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L40), [`power`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L73) | Round displayed measurements, estimate periodicity for pitch and accumulate signal energy. Separating energy from periodicity lets unvoiced input have a level without a fictitious fundamental. |
| [`measure`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L79) | Compute block measurements for stats, the game and the waveform. Clipping and usable speech are different questions. |
| [`SpeechGate::SpeechGate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L97), [`SpeechGate::reset`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L104), [`SpeechGate::active`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L105) | Construct the recurrent Silero detector, clear its memory on discontinuities and infer activity across audio blocks. Reusing recurrent state improves continuity within a stream only. |
| [`SpeechWindows::Impl::clear`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L150), [`SpeechWindows::Impl::chunk`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L157) | Reset buffers and assemble time-bounded PCM into a recognition request. The provisional flag keeps revisions distinguishable. |
| [`SpeechWindows::Impl::finish`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L161), [`SpeechWindows::Impl::cut`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L166), [`SpeechWindows::Impl::append`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L194) | Finish a phrase, cut long windows and append incoming samples. This bounds decoder input while retaining speech near a boundary. |
| [`SpeechWindows::SpeechWindows`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L221), [`SpeechWindows::~SpeechWindows`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L229), [`SpeechWindows::push`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L231), [`SpeechWindows::flush`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L261) | Own the segmenter, feed new blocks and drain the last phrase at end of input. A final pause is unnecessary for a file that ends mid-sentence. |
| [`transform`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L279), [`LogMel::LogMel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L304), [`LogMel::features`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L329) | The Fourier transform supplies spectra. The constructor prepares reusable windows and Mel filters and the feature method produces the normalized model input. Reuse avoids setting up the same filters per phrase. |
| [`thread_budget`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L364) | Limit the CPU decoder pool so vision and audio can run together. |
| [`append_piece`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L370), [`segments`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L394) | Append vocabulary pieces and turn timestamp tokens into time-bounded caption rows. Punctuation and whitespace depend on how pieces join. |
| [`model_path`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L430), [`whisper_device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L446) | Resolve an intact model tree, then check processor policy, runtime support and FP16 availability. A missing optional accelerator must leave a usable CPU path. |
| [`EnglishASR::Impl::load`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L479), [`EnglishASR::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L501) | Build one decoder and a compatible Mel transform, choosing the GPU when permitted and a supported CPU compute type otherwise. Translation requires a multilingual checkpoint. |
| [`EnglishASR::EnglishASR`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L509), [`EnglishASR::~EnglishASR`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L511), [`EnglishASR::usingGpu`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L512) | Own the recognition worker through its implementation object and expose the runtime choice without leaking model lifetimes into the UI. |
| [`EnglishASR::transcribe`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L514), [`EnglishASR::Impl::decode`](https://github.com/LeEz1219/Lie2Me/blob/main/src/audio.cpp#L531) | Reject invalid windows, ignore silence, encode once, detect language when required, construct the transcription or translation prompt and search for tokens. A failed GPU window gets one CPU retry. |

### [src/camera.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`infrared`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L15) | Identify likely infrared devices to keep color cameras first when offering an automatic choice. |
| [`Device::Device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L22), [`Device::~Device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L23), [`Device::Device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L24), [`Device::operator=`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L25) | Scope the V4L2 handle to a single owner and forbid copying to avoid closing another object's file descriptor. |
| [`Device::query`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L27), [`Device::captures`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L35), [`Device::modes`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L44) | Query capabilities, distinguish capture endpoints from metadata nodes and list usable modes. An accessible device node alone says little about image support. |
| [`enumerate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L72), [`modeFor`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L115), [`choices`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L131), [`preferred`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L146) | Enumerate candidate nodes and rank formats, dimensions and frame rates before opening a stream. A fallback should sacrifice format preference before sacrificing the user's camera choice. |
| [`devices`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L176), [`capture`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera.cpp#L188) | Supply the UI inventory and construct the selected camera and microphone arguments from it. A missing selection fails explicitly. |

### [src/camera_qt.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera_qt.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`deviceListing`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera_qt.cpp#L13) | Run the installed FFmpeg device listing with a deadline and read its diagnostic stream. Device listing commonly returns a nonzero exit status even when it lists inputs. |
| [`devices`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera_qt.cpp#L31), [`capture`](https://github.com/LeEz1219/Lie2Me/blob/main/src/camera_qt.cpp#L35) | Delegate parsing and input construction to the driver-specific helpers. Refresh inventory at start to catch removed equipment. |

### [src/desktop.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`DesktopApp::showFolder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L41) | Open the folder created by the exporter through the native desktop. |
| [`Bridge::Call::~Call`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L61), [`Bridge::Bridge`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L71), [`Bridge::~Bridge`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L73) | Keep message and web-view lifetimes bounded by the bridge, and join the worker during shutdown. A pending reply needs its native handle until delivery. |
| [`Bridge::loop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L81), [`Bridge::deliver`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L103) | Serialize native actions on one worker, then deliver replies through the UI event loop. Inference and filesystem calls must not freeze painting. |
| [`Bridge::message`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L114), [`Bridge::decide`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L155) | Decode incoming requests and restrict navigation around the installed page, keeping the native bridge away from remote pages. |
| [`desktop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop.cpp#L168) | Construct the GTK window and WebKit host, connect handlers and run the event loop. Smoke mode uses a hidden surface and an explicit result. |

### [src/desktop_qt.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`DesktopApp::showFolder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L22) | Queue opening a local folder on the QApplication thread because GUI calls belong on that thread. |
| [`LocalAssets::LocalAssets`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L33), [`LocalAssets::interceptRequest`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L34) | Bind the canonical UI directory and reject other origins. Inline image previews remain possible without an HTTP service. |
| [`LocalPage::acceptNavigationRequest`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L45), [`LocalPage::LocalPage`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L50) | Bind a web page to its initial URL and restrict main-frame navigation to that document. |
| [`Bridge::Bridge`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L64), [`Bridge::~Bridge`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L69), [`Bridge::postMessage`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L74) | Own a one-worker pool, drain it on teardown and resolve requests via futures. The native chooser runs on the GUI thread. Limits on message size and pending count bound queued work. |
| [`clientScript`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L120) | Inject the bundled WebChannel client and a promise adapter before page scripts. Both hosts can use the same JavaScript call sites. |
| [`desktop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/desktop_qt.cpp#L145) | Create a private profile, view and channel with a local icon and navigation guard. A renderer termination or smoke timeout produces failure. |

### [src/export.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`field`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L37), [`number`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L42), [`flag`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L46) | Read optional JSON fields with explicit type checks so absent measurements survive as empty or fallback values. |
| [`escape`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L48), [`name`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L63), [`track`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L78), [`pct`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L79), [`seconds`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L80), [`metric`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L81) | Escape HTML and present labels, tracks, percentages, seconds and metric values consistently. Escaping is essential for free-text notes and captions. |
| [`millis`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L89), [`clockText`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L93), [`at`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L103), [`count`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L104) | Convert timestamps into clock strings, look up indexed rows and extract counts. Shared rounding prevents conflicting subtitle and page times. |
| [`table`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L106), [`csv`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L122), [`finalCues`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L153), [`subtitles`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L166) | Create tables, quote CSV data, retain finalized cues and produce per-track SubRip text. Superseded drafts would otherwise duplicate speech. |
| [`chart`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L190), [`expressionSummary`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L246), [`comparison`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L276) | Draw inline charts and summarize expressions and participant comparisons. Keeping visualization self-contained allows offline reading. |
| [`timing`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L296), [`countsTable`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L314), [`report`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L320) | Format timing and count details and assemble the printable HTML document. Diagnostic context travels with results. |
| [`prepare`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L459), [`export_bundle`](https://github.com/LeEz1219/Lie2Me/blob/main/src/export.cpp#L472) | Prepare export content and write it into a new report directory, cleaning incomplete output after errors. Export should never overwrite an earlier session. |

### [src/expression.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`center`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L23), [`alignFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L33), [`probabilities`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L81), [`smooth`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L95) | Find the alignment center, warp to the expected face geometry, convert logits into normalized scores and smooth repeated estimates. Scores are model outputs, independent of the practice labels. |
| [`LargeExpression::infer`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L115), [`LargeExpression::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L120), [`LargeExpression::invalidate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L140) | Run the large classifier off the tracking thread and invalidate work tied to an old face. A result crossing a reset could otherwise be assigned to another observation. |
| [`LargeExpression::LargeExpression`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L146), [`LargeExpression::device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L151), [`LargeExpression::reset`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L152), [`LargeExpression::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L156) | Initialize the heavy worker, report its backend, reset its state and coordinate image submissions with results. Asynchronous operation limits interference with tracking. |
| [`options`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L179), [`ExpressionModel::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L203), [`ExpressionModel::Impl::infer`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L207) | Create bounded ONNX session options and a lightweight classifier. Face alignment and tensor preprocessing must match the exported network. |
| [`ExpressionModel::ExpressionModel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L215), [`ExpressionModel::~ExpressionModel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L217), [`ExpressionModel::useFmae`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L218), [`ExpressionModel::usingFmae`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L222), [`ExpressionModel::reset`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L223), [`ExpressionModel::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/expression.cpp#L228) | Manage both models, choose FMAE when requested and usable, clear history at boundaries and return optional scores to the measurement worker. |

### [src/fmae.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`registry`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L24) | Load or look up a backend once under a mutex. Windows and Linux use application-relative plugin paths. Apple uses its linked Metal registry. |
| [`adapters`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L65), [`backend`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L91) | Enumerate real GPU classes, skip known software adapters, check spare memory and initialize the requested device. CPU workers have a thread limit. |
| [`context`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L106), [`cpuOverride`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L113), [`graphicsDevices`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L118) | Allocate graph metadata, honor the troubleshooting override and expose device descriptions from the same registry used during inference. |
| [`Model::Impl::weight`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L139), [`Model::Impl::linear`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L144), [`Model::Impl::norm`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L149) | Read weights with the expected dimensions and construct reusable linear and normalization operations. A single fixed stream layout avoids parsing a training graph at runtime. |
| [`Model::Impl::attention`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L154), [`Model::Impl::build`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L166), [`Model::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L187) | Construct attention and transformer blocks, allocate persistent graph buffers and transfer validated weights once. Each prediction can reuse allocations. |
| [`Model::Model`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L215), [`Model::~Model`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L241), [`Model::device`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L242) | Try only permitted device classes before the CPU, own resources with the model and report the actual chosen device. The preference alone cannot describe a fallback. |
| [`Model::predict`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L247), [`testModel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae.cpp#L260) | Validate patch dimensions, execute the graph and require finite class logits. The updater also performs a trial prediction to catch runtime failures before activation. |

### [src/fmae_weights.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`check`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L15), [`u16`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L19), [`u32`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L20) | Check format assumptions and decode little-endian header integers explicitly. Corrupt offsets must not cause unbounded reads. |
| [`elements`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L28), [`positions`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L38), [`convert`](https://github.com/LeEz1219/Lie2Me/blob/main/src/fmae_weights.cpp#L86) | Validate tensor element counts and positional layout, then extract the required arrays in inference order. Only the supported checkpoint structure can be converted. |

### [src/game.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Game::Track::update`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L13), [`Game::Track::score`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L41) | Accumulate usable time, maintain fast and baseline estimates, freeze fifty calibration samples and normalize change. Both upward and downward deviations can move the percentile. The strongest absolute changes supply the highlights. |
| [`Game::record`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L57) | Assemble timestamped readings from sufficiently recent, calibrated signals. Storing snapshots prevents later samples from changing the baseline attached to an earlier reading. |
| [`Game::pitch`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L71), [`Game::resetFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L78), [`Game::audio`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L89), [`Game::video`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L100) | Update pitch, clear face-specific history on loss, and ingest gated audio and video observations. The meter never observes a truth label. |
| [`Game::empty`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L153), [`Game::state`](https://github.com/LeEz1219/Lie2Me/blob/main/src/game.cpp#L161) | Construct an explicit unavailable state or combine fresh cues and rank the current change against their baseline. A gap or insufficient evidence should yield no score. |

### [src/lips.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`verify`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L47), [`meanFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L74), [`threads`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L109) | Validate visual model assets, read the alignment template and budget CPU threads. Fail early on a layout the encoder cannot consume. |
| [`quantile`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L113), [`center`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L122), [`eyeGap`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L124), [`changed`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L126) | Compute robust geometry summaries, eye centers and separation, and detect discontinuities before treating successive mouths as the same track. |
| [`validateFrame`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L130), [`validated`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L135) | Check frame dimensions and storage before image operations. Shared validation prevents malformed RGB input from reaching an unchecked pixel read. |
| [`addLogs`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L163), [`beam`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L169) | Accumulate alternate log paths stably and search candidate CTC prefixes. Combining probability mass over paths avoids deciding solely from the highest-scoring frame token. |
| [`quality`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L211), [`installed`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L245) | Screen crop sequences and test asset availability. A present file and a usable sequence answer separate questions. |
| [`sampleIndices`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L252), [`crop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L284) | Select indices on the model time grid and generate aligned mouth images. A change in camera frame rate should not directly change speech rate in the network. |
| [`activity`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L322), [`quietBoundary`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L343) | Estimate inter-crop activity and identify low-motion positions for splitting long utterances, reducing cuts through moving lips. |
| [`render`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L393), [`bestPath`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L412) | Turn tokens into text and compute the greedy path by handling blanks and repeats. This provides a low-cost alternative to a wider decoder search. |
| [`openEncoder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L427), [`decode`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L448) | Open the ONNX encoder with the expected session configuration and convert scores or hidden states into a caption hypothesis. |
| [`VisualSpeech::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L470), [`VisualSpeech::VisualSpeech`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L512), [`VisualSpeech::~VisualSpeech`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L515), [`VisualSpeech::reference`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L516) | Construct and release a visual recognizer, expose the fixed reference geometry and keep model data scoped to that recognizer. |
| [`VisualSpeech::locate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L518), [`VisualSpeech::predict`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L531), [`VisualSpeech::transcribeCrops`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L600), [`VisualSpeech::transcribe`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L623) | Locate a usable face, run prediction and transcribe either prepared crops or source frames. The crop entry point also supports isolated decoder comparisons. |
| [`Input::t`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L705), [`Input::precise`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L709), [`clipEnd`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L719), [`screen`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L730) | Expose input timestamps and landmark availability, bound the final clip and exclude samples that cannot support a usable caption. |
| [`LipStream::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L793), [`LipStream::Impl::finish`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L811), [`LipStream::Impl::setStatus`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L823), [`LipStream::Impl::notice`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L828) | Set up the stream's preparation and decoder workers, coordinate completion and publish status or warnings. A local tracking problem need not stop unrelated analysis. |
| [`LipStream::Impl::skip`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L839), [`LipStream::Impl::push`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L850), [`LipStream::Impl::mark`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L883), [`LipStream::Impl::next`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L922) | Account for skipped work, enqueue input and match it with later tracking marks before consuming the next item. Bounded waits keep stalled tracking from blocking live video. |
| [`LipStream::Impl::conflicted`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L944), [`LipStream::Impl::submit`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L950), [`LipStream::Impl::commit`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L970) | Screen conflicts, submit a draft or final job and advance the utterance boundary. Committing a prefix preserves an unconsumed tail for the next utterance. |
| [`LipStream::Impl::closeGap`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L987), [`LipStream::Impl::gap`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L994), [`LipStream::Impl::paused`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1004) | Track interruptions, close a gap and decide when processing may resume. Missing video is different from observed stillness. |
| [`LipStream::Impl::store`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1021), [`LipStream::Impl::anchor`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1053), [`LipStream::Impl::alignOne`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1095), [`LipStream::Impl::clearAnchors`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1116) | Store crops, maintain landmark anchors, align a pending sample and reset anchors after a break. Reusing compatible geometry limits jitter. |
| [`LipStream::Impl::reject`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1123), [`LipStream::Impl::flush`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1128), [`LipStream::Impl::accept`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1148) | Reject or accept each candidate observation and flush remaining samples at a boundary. Rejected observations still contribute to coverage diagnostics. |
| [`LipStream::Impl::prepareLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1183), [`LipStream::Impl::processJob`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1225), [`LipStream::Impl::decodeLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1264) | The preparation worker turns timed input into jobs. The job handler runs inference and emits results, and the decoder loop serializes jobs so newer revisions can replace drafts in order. |
| [`LipStream::LipStream`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1285), [`LipStream::~LipStream`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1289), [`LipStream::push`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1290), [`LipStream::mark`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1291), [`LipStream::finish`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1292) | Own the asynchronous pipeline and provide the session with input, tracking-mark and completion methods. The destructor and explicit drain protect worker lifetimes. |
| [`LipStream::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1293), [`LipStream::dropped`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1297), [`LipStream::dropped_frames`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1298), [`LipStream::failed`](https://github.com/LeEz1219/Lie2Me/blob/main/src/lips.cpp#L1299) | Return current status, counts for dropped work and frames, and fatal failures. These are separate from the quality of returned words. |

### [src/main.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`stopped`](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp#L20), [`envpath`](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp#L21) | Set a signal-safe interruption flag and resolve environment overrides through the UTF-8 path adapter. Cleanup runs in normal control flow. |
| [`checkCamera`](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp#L27) | Exercise the actual camera path with a time and frame bound, without microphone, model workers or report writing. |
| [`mainLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp#L60), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/src/main.cpp#L237) | Parse switches, establish application and model roots, select desktop or console processing, and map top-level exceptions to an exit status. |

### [src/media.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`check`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L27), [`Input::~Input`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L49) | Turn FFmpeg return codes into failures and release streams, pipes or helper processes. Shutdown must work even after partial initialization. |
| [`Input::remember`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L74), [`Input::drain`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L85), [`Input::diagnosis`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L106) | Retain bounded diagnostic text, drain the helper's stderr and convert failures to an actionable reason. A noisy helper must not block its own media pipe. |
| [`Input::progress`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L139), [`Input::interrupted`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L143), [`Input::pull`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L151), [`Input::open`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L186) | Track read progress and interruptions, pull bytes and open either a file or a process-backed stream. Cancellation must break a stalled input. |
| [`rate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L266), [`FramePool::acquire`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L278) | Interpret frame rates and reuse RGB frame storage only after its consumers release it. Shared immutable frames avoid independent preview and inference copies. |
| [`Decoder::~Decoder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L306), [`Decoder::init`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L313), [`Decoder::image`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L326) | Manage decoder, resampler and scaler resources, initialize for the selected stream and produce display-oriented images. Rotation must be reflected in downstream geometry too. |
| [`command`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L374), [`probe`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L390) | Assemble capture arguments and inspect file streams and duration. Probe results decide whether a selected track can actually run. |
| [`Feed::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/media.cpp#L428) | Demux, decode, convert timestamps and deliver video or PCM through callbacks. Handle delayed frames and end-of-stream draining so the last observations are included. |

### [src/model_catalog.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`included`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L9), [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L28), [`hex`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L32), [`digits`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L35) | Parse the compiled manifest and validate format, hexadecimal digests and decimal identifiers. Remote metadata cannot add arbitrary local paths. |
| [`googleMetadata`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L38), [`date`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L44), [`sibling`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L49) | Build approved metadata queries, parse dates and locate a particular published file. Repository-level timestamps alone cannot prove weights changed. |
| [`files`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L57), [`label`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L102) | Expand a track into bounded files and verified revision metadata, then derive a human-readable version label. |
| [`latest`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_catalog.cpp#L115) | Compare publisher generations, revisions, dependencies and digests to the installed track. Reject incompatible structures before presenting an update. |

### [src/model_manager.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`checkpoint`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L18), [`checksum`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L25), [`verified`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L74) | Check cancellation, stream local digests and match each candidate against the expected length and checksum. An interrupted check cannot establish trust. |
| [`Track::action`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L88), [`Track::total`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L93), [`Track::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L99), [`Track::inspect`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L108) | Derive the available action, byte count and UI state from readiness and offered revisions. Inspection checks whether the local pack is whole. |
| [`Stage::Stage`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L138), [`Stage::~Stage`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L143) | Create a uniquely named directory under the profile store and remove it on scope exit unless explicitly retained. Cancellation and failure share cleanup. |
| [`completeVisionPack`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L153), [`testModel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L177) | Complete a legacy vision pack from verified files when possible and test candidate runtimes before changing the active model. |
| [`ModelManager::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L209), [`ModelManager::Impl::save`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L244) | Reconstruct tracks from local preferences and the selected model tree. Save model choices as a coherent snapshot so a partial install cannot become active. |
| [`ModelManager::Impl::retire`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L256), [`ModelManager::Impl::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L273), [`ModelManager::Impl::progress`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L279) | Retire only an owned obsolete pack, report current track states and publish progress under synchronization. Bundled files are shared inputs. |
| [`ModelManager::Impl::check`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L284) | Verify local tracks and request bounded publisher metadata. An offline or incompatible publisher must leave a working installation usable. |
| [`ModelManager::Impl::restoreExpression`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L324) | Fetch and check a large checkpoint, convert only the required tensors and remove scratch data. The source digest and converted digest refer to different byte streams. |
| [`ModelManager::Impl::install`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L349) | Select verified local copies or download missing data into staging, convert special assets, exercise the model, save the new manifest and retire the superseded pack. |
| [`ModelManager::Impl::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L447), [`ModelManager::Impl::action`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L472) | Resolve the job in one worker and validate each command against its current track state. Cancellation requests cooperative stop and a second modifying operation cannot overlap. |
| [`ModelManager::ModelManager`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L507), [`ModelManager::~ModelManager`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L509), [`ModelManager::action`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L510), [`ModelManager::configure`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_manager.cpp#L513) | Own the worker, expose model actions and snapshot selected roots, enabled tracks, processor and digest constraints into the next session's options. |

### [src/model_transfer.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_transfer.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`download`](https://github.com/LeEz1219/Lie2Me/blob/main/src/model_transfer.cpp#L13) | Stream HTTPS through a curl child with bounded time, size and redirects, optionally requesting an exact byte range. Account for bytes again while copying, propagate cancellation and remove partial destinations. |

### [src/reference.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`measurements`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L17), [`validate_labels`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L34), [`session_key`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L42) | Sort and validate finite feature values, restrict labels to known Boolean keys and map session identifiers to stable digests. Consistent order lets numeric distances mean the same thing across files. |
| [`Validation::permitsRank`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L55), [`Validation::accuracy`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L58), [`Counts::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L67), [`Counts::rank`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L79) | Gate display using per-class support and accuracy. Compute balanced accuracy, expose validation counts and decide which comparisons can be ranked. |
| [`weights`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L84), [`inclusive`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L102), [`Nearest::yes`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L107), [`nearest`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L114) | Construct feature scales, retain equal-distance neighbors and count positive votes after excluding ineligible observations. A tie at the cutoff must not depend on insertion order. |
| [`Profile::fit_group`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L149), [`Profile::fit`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L197) | Fit within compatible feature schemas and labels, withholding a session when measuring generalization. Vectors with different missing features cannot simply be subtracted. |
| [`ReferenceSnapshot::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L217), [`ReferenceSnapshot::Impl::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L235), [`ReferenceSnapshot::ReferenceSnapshot`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L252), [`ReferenceSnapshot::estimate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L254) | Hold a fitted view of saved examples, expose coverage and produce estimates for compatible new observations. Fixed snapshots avoid learning from a session while scoring it. |
| [`ReferenceStore::ReferenceStore`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L303), [`ReferenceStore::current_locked`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L323), [`ReferenceStore::status`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L328), [`ReferenceStore::snapshot`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L333) | Load stored observations, rebuild the cached view under lock when needed and return its status or a stable snapshot. |
| [`ReferenceStore::add`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L345), [`ReferenceStore::clear`](https://github.com/LeEz1219/Lie2Me/blob/main/src/reference.cpp#L366) | Validate and persist new examples or clear the store and invalidate cached comparisons. Changes to the persistent examples apply to future snapshots. |

### [src/session.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`latency`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L15), [`chronological`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L35), [`increment`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L38), [`uniqueCounts`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L39) | Normalize delay diagnostics, sort results by source time, update counters and count distinct captions. A caption revision is different from another utterance. |
| [`Session::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L84), [`Session::Impl::warn`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L89), [`Session::Impl::skip`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L95), [`Session::Impl::cancel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L110) | Construct the per-session graph, collect warnings and skips and propagate stop to workers and any recovery pass. |
| [`Session::Impl::clock`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L116), [`Session::Impl::stale`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L122), [`Session::Impl::refTime`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L126) | Compute presentation and measurement clocks, detect stale streams and choose a reference timestamp grounded in captured data. Wall time and source time can diverge. |
| [`Session::Impl::compare`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L127), [`Session::Impl::refLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L136) | Schedule comparison windows and run participant matching on a separate consumer. A latest-only queue keeps expensive reference work off the tracker. |
| [`Session::Impl::veto`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L155), [`Session::Impl::publish`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L173) | Veto incompatible visual intervals and merge incoming caption drafts or final rows by identity. A new result must not resurrect a vetoed interval. |
| [`Session::Impl::loadTrack`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L220), [`Session::Impl::init`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L262) | Start only requested models with usable tracks, isolate load errors, and overlap independent initialization where possible. Vision must exist before the expression extension. |
| [`Session::Impl::tracked`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L305), [`Session::Impl::videoLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L360), [`Session::Impl::audioLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L405) | Consume tracked measurements, process frames in the vision worker and decode utterances in the audio worker. Each publishes through synchronized session state. |
| [`Session::Impl::submit`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L433), [`Session::Impl::pace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L448), [`Session::Impl::input`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L459) | Submit bounded speech work, pace ordinary file playback and build media callbacks. Fast analysis can wait for capacity where live input cannot. |
| [`Session::Impl::captureLoop`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L485) | Drive one selected input with error and termination handling so consumers can drain when capture stops. |
| [`Session::Impl::repair`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L560) | Conditionally rerun an intact recording without the real-time deadline. Accept only complete frame, audio, model and drop checks. Retain first-pass diagnostics on failure or cancellation. |
| [`Session::Impl::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L628) | Orchestrate startup, feeding, queue closure, worker joins, optional recovery and terminal state. Finishing input precedes completion of outstanding inference. |
| [`Session::Impl::ack`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L734), [`Session::Impl::state`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L746), [`Session::Impl::action`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L873) | Acknowledge delivered changes, build UI or report snapshots and apply allowed mutations such as stopping, adding notes or saving a label. Report generation excludes the live game meter. |
| [`Session::Session`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L943), [`Session::~Session`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L944), [`Session::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L945), [`Session::done`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L946), [`Session::cancel`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L947) | Own the opaque implementation, run it on the caller's worker, report completion and propagate shutdown. Clients do not manipulate individual worker locks. |
| [`Session::state`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L948), [`Session::action`](https://github.com/LeEz1219/Lie2Me/blob/main/src/session.cpp#L949) | Forward read-only snapshots and interactive requests through a narrow facade shared by both desktop hosts. |

### [src/stats.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Stats::record`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L6), [`Stats::video`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L34), [`Stats::audio`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L49) | Record per-signal aggregates and feed video and audio measurements on their respective source clocks. A missing metric does not count as a zero. |
| [`Stats::features`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L55), [`Stats::summary`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L104), [`Stats::timeline`](https://github.com/LeEz1219/Lie2Me/blob/main/src/stats.cpp#L126) | Assemble window features for participant comparison, summarize the session and emit one-second timeline rows. These products have different time horizons. |

### [src/util.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`hash`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L21), [`uuid`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L29) | Generate a deterministic digest where repeatable grouping matters and a new random identifier for independent outputs or sessions. |
| [`write_private`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L35), [`run_command`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L65) | Write private files with replacement safeguards and invoke native commands with argument vectors. Avoid shell interpolation of user paths. |
| [`preview`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L101), [`graphicsInventory`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L150), [`inventory`](https://github.com/LeEz1219/Lie2Me/blob/main/src/util.cpp#L156) | Produce compressed previews and report available graphics adapters and installed model families. Inventory is cheaper than loading full inference graphs. |

### [src/vision.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`checked`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L29), [`validate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L39), [`makeImage`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L51) | Validate task results and input bounds and wrap RGB memory for MediaPipe. The source frame must outlive the call that consumes its pixels. |
| [`Detector::Detector`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L62), [`Detector::Detector`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L71), [`Detector::operator=`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L72), [`Detector::~Detector`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L73) | Own one task handle. Copy operations are deleted so the matched cleanup function runs once per handle. |
| [`Owned::Owned`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L86), [`Owned::Owned`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L87), [`Owned::operator=`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L88), [`Owned::~Owned`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L89), [`Owned::reset`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L90), [`Owned::detect`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L96) | Give detector outputs scoped ownership and clear an old result before the next detection. MediaPipe allocates nested result fields with its own release contract. |
| [`PoseWorker::run`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L115), [`PoseWorker::PoseWorker`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L129), [`PoseWorker::~PoseWorker`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L131), [`PoseWorker::submit`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L136), [`PoseWorker::wait`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L141), [`PoseWorker::last`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L145) | Maintain a dedicated pose worker. Submit a bounded unit of work, wait for a result when needed and reuse a valid previous observation when a pose evaluation is skipped. |
| [`Point::operator+`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L150), [`Point::operator-`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L151), [`Point::operator/`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L152), [`Point::inside`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L153), [`Point::pair`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L154), [`distance`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L157), [`bounded`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L160) | Implement vector arithmetic, coordinate validity, pair conversion, distance and clamping. Shared geometry keeps derived measurements in compatible units. |
| [`BlazeFace::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L168), [`BlazeFace::BlazeFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L172), [`BlazeFace::~BlazeFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L173), [`BlazeFace::locate`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L175) | Hold the short-range face detector and return landmarks suitable for visual speech alignment when a crop can be supported. |
| [`Vision::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L209), [`Vision::Impl::poseDue`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L214), [`Vision::Impl::pair`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L225), [`Vision::Impl::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L264), [`Vision::Vision`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L308), [`Vision::~Vision`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L310), [`Vision::useFmae`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L311), [`Vision::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L314), [`Vision::processPair`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L315) | Coordinate face and pose tasks, choose when a new pose is due, process current observations or pipeline a pair and attach FMAE on demand. |
| [`clipped`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L327), [`rounded`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L328), [`midpoint`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L329), [`roll`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L330), [`pixels`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L335) | Bound and round reported values, derive midpoints, orientation and pixel coordinates from landmarks. Display rounding happens after geometry. |
| [`line`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L349), [`headAngles`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L358), [`green`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L380), [`contrast`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L384) | Draw or sample geometric features, estimate head orientation, extract green-channel values and compute contrast. These helpers feed overlays and quality checks. |
| [`Border::Border`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L404), [`Border::changed`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L417), [`copyCorners`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L433), [`translation`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L442) | Compare the frame border and corner samples for scene or camera motion. Apparent participant movement may have been caused by the camera. |
| [`event`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L513), [`quantile`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L518), [`Pulse::step`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L531) | Emit timed events, estimate robust quantiles and advance a pulse detector for threshold crossings. Counting state transitions avoids one event per positive frame. |
| [`coefficients`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L571), [`has`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L582), [`shapeScores`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L585), [`eyeScore`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L604) | Extract named blendshapes, check signal availability and combine features into expression and eye estimates. Missing coefficients cannot automatically support a positive event. |
| [`Measurements::Impl::clearFace`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L629), [`Measurements::Impl::clear`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L640), [`Measurements::Impl::holdEvents`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L647) | Clear per-face and global histories or inhibit events during a disturbance. This limits carryover across cuts, tracking loss and new subjects. |
| [`Measurements::Impl::camera`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L666), [`Measurements::Impl::body`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L695) | Measure scene stability and use visible pose points to update body motion, scale and geometry. Partial or ambiguous poses cannot support every signal. |
| [`Measurements::Impl::happy`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L744), [`Measurements::Impl::expressions`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L767), [`Measurements::Impl::mouth`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L788) | Track smile-related observations, integrate classifier scores and calculate mouth behavior. Shape coefficients and learned class scores remain distinct. |
| [`Measurements::Impl::face`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L829), [`Measurements::Impl::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L909) | Combine landmarks and timed features into frame observations with optional overlays. Quality and subject count govern which downstream consumers get values. |
| [`Measurements::Measurements`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L976), [`Measurements::~Measurements`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L982), [`Measurements::useFmae`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L983), [`Measurements::process`](https://github.com/LeEz1219/Lie2Me/blob/main/src/vision.cpp#L987) | Provide the public measurement lifetime, optional expression extension and processing entry point used by the vision wrapper and controlled tests. |

### [src/visual_decoder.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`logSum`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L22), [`Reader::Reader`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L37), [`Reader::get_model_id`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L38), [`Reader::get_file`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L39) | Accumulate alternative log scores safely and expose prepared byte streams through CTranslate2's reader interface. The decoder needs only the converted inference weights. |
| [`Choice::operator<`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L60), [`joint`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L67), [`expand`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L73) | Order beam candidates, combine evidence and expand a prefix with possible next tokens. Bounded search makes the compute budget predictable at a given width. |
| [`PrefixEvidence::PrefixEvidence`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L117), [`PrefixEvidence::before`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L128), [`PrefixEvidence::extension`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L134), [`PrefixEvidence::complete`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L143), [`PrefixEvidence::extend`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L145) | Initialize CTC evidence and compute prefix, extension and completion scores with separate blank and repeated-symbol paths. Extension reuses already computed evidence. |
| [`VisualDecoder::Impl::Impl`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L170), [`VisualDecoder::VisualDecoder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L174), [`VisualDecoder::~VisualDecoder`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L178), [`VisualDecoder::predict`](https://github.com/LeEz1219/Lie2Me/blob/main/src/visual_decoder.cpp#L180) | Create and own the attention decoder, consume encoder states and return the selected token sequence. The public interface hides model-specific storage and search state. |

### [include/capture_devices.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/capture_devices.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`parse`](https://github.com/LeEz1219/Lie2Me/blob/main/include/capture_devices.hpp#L10) | Interpret DirectShow monikers or AVFoundation sections and identifiers, exclude displays and disambiguate duplicate labels. A friendly name alone need not uniquely identify an input. |
| [`select`](https://github.com/LeEz1219/Lie2Me/blob/main/include/capture_devices.hpp#L79) | Validate current device IDs against the list and construct preferred and fallback FFmpeg arguments for the same input. Empty selections disable the corresponding track. |

### [include/channel.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`allowTrackingBurst`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L16) | Permit at most two extra waiting images when their timestamp span is at most 140 ms. This absorbs short inference stalls without allowing sustained queue growth. |
| [`Channel::Channel`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L31), [`Channel::send`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L36) | Require positive capacity and select blocking, drop or replacement behavior at send time. The queue and its peak are updated together under the mutex. |
| [`Channel::receive`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L56), [`Channel::pending`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L66), [`Channel::close`](https://github.com/LeEz1219/Lie2Me/blob/main/include/channel.hpp#L70) | Receive in FIFO order, inspect occupancy and wake waiters at close. Consumers may drain items accepted before closure. |

### [include/common.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/common.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`AudioBlock::duration`](https://github.com/LeEz1219/Lie2Me/blob/main/include/common.hpp#L19) | Translate the stored PCM sample count to seconds with the shared audio format so timing follows actual decoded samples. |

### [include/cpu.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/cpu.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`configureInferenceMemory`](https://github.com/LeEz1219/Lie2Me/blob/main/include/cpu.hpp#L17), [`releaseInferenceMemory`](https://github.com/LeEz1219/Lie2Me/blob/main/include/cpu.hpp#L26), [`availableProcessors`](https://github.com/LeEz1219/Lie2Me/blob/main/include/cpu.hpp#L33) | Tune and trim glibc arenas only where available. Respect Linux CPU affinity when budgeting workers and fall back to a portable concurrency estimate elsewhere. |

### [include/desktop_app.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`DesktopApp::~DesktopApp`](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp#L19), [`DesktopApp::DesktopApp`](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp#L23), [`DesktopApp::fileinfo`](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp#L28) | Construct profile-scoped services and probe an optional file. Shutdown requests cancellation before joining the worker. |
| [`DesktopApp::action`](https://github.com/LeEz1219/Lie2Me/blob/main/include/desktop_app.hpp#L36) | Dispatch the allowlisted JSON commands. Check session and model-task preconditions, persist settings, freeze session options and export reports through native APIs. |

### [include/ffmpeg_qt.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/ffmpeg_qt.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`ffmpegPath`](https://github.com/LeEz1219/Lie2Me/blob/main/include/ffmpeg_qt.hpp#L8) | Resolve a bundled capture executable first, then use supported system locations. Listing and capture need compatible device drivers. |

### [include/game.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/game.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Game::Game`](https://github.com/LeEz1219/Lie2Me/blob/main/include/game.hpp#L40) | Record whether the session has video. Signal selection and readiness depend on the input tracks. |

### [include/lips_benchmark.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/lips_benchmark.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`words`](https://github.com/LeEz1219/Lie2Me/blob/main/include/lips_benchmark.hpp#L16), [`distance`](https://github.com/LeEz1219/Lie2Me/blob/main/include/lips_benchmark.hpp#L58), [`argument`](https://github.com/LeEz1219/Lie2Me/blob/main/include/lips_benchmark.hpp#L74) | Normalize UTF-8 transcripts consistently, compute edit distance and check CLI arguments. Reproducible scoring needs an explicit tokenization contract. |

### [include/media.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/media.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Source::kinds`](https://github.com/LeEz1219/Lie2Me/blob/main/include/media.hpp#L12), [`Source::select`](https://github.com/LeEz1219/Lie2Me/blob/main/include/media.hpp#L20) | Describe available tracks and apply a valid audio or video selection. Only selected streams consume worker resources. |

### [include/processor.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`processorName`](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp#L12), [`parseProcessor`](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp#L21) | Round-trip stable policy names across JSON and CLI, rejecting unknown strings. Driver indices are not stable across reboots. |
| [`allowCuda`](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp#L27), [`gpuOrder`](https://github.com/LeEz1219/Lie2Me/blob/main/include/processor.hpp#L32) | Admit CUDA only for permitted modes and provide an ordered, bounded list of compatible expression backends. Explicit choices never silently switch to another GPU class. |

### [include/session.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/session.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Options::modelRoot`](https://github.com/LeEz1219/Lie2Me/blob/main/include/session.hpp#L13) | Resolve a model-specific override before the common model directory, so updated packs can coexist with bundled assets. |

### [include/settings.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`validLayout`](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp#L6), [`validTheme`](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp#L25) | Require every card and summary tile exactly once in its permitted group and validate the theme enumeration. Invalid preferences cannot break page layout. |
| [`load`](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp#L29), [`processor`](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp#L44), [`update`](https://github.com/LeEz1219/Lie2Me/blob/main/include/settings.hpp#L50) | Recover valid fields independently, expose a typed processor and validate a single change before persisting the whole settings object. One preference change preserves other fields. |

### [include/stats.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/stats.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Stats::Metric::add`](https://github.com/LeEz1219/Lie2Me/blob/main/include/stats.hpp#L8), [`Stats::clock`](https://github.com/LeEz1219/Lie2Me/blob/main/include/stats.hpp#L35) | Add an observation to metric accumulators and align the feature clock with the streams in use. Time windows must be comparable across sources. |

### [include/util.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`pathUtf8`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L24), [`utf8Path`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L28) | Translate between filesystem paths and UTF-8 at application boundaries, especially on Windows with native wide paths. |
| [`now`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L31), [`epoch`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L34), [`rnd`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L37), [`str`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L41) | Separate monotonic timing from epoch timestamps and round or format output at the requested precision. |
| [`quantile`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L46), [`tail`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L53), [`trim`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L56) | Compute order statistics, bound retained data and normalize incidental whitespace for display or parsing. |
| [`getstr`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L60), [`has`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L63), [`dump`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L64), [`read`](https://github.com/LeEz1219/Lie2Me/blob/main/include/util.hpp#L67) | Read typed string members, test collection membership and serialize or load data. Central accessors make absent and malformed fields predictable. |

### [include/visual_decoder.hpp](https://github.com/LeEz1219/Lie2Me/blob/main/include/visual_decoder.hpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`PrefixEvidence::PrefixEvidence`](https://github.com/LeEz1219/Lie2Me/blob/main/include/visual_decoder.hpp#L28) | Provide the default evidence state used while setting up incremental CTC candidates. |

### [ui/app.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js)

| Source entry | Behavior and rationale |
| --- | --- |
| [`$`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L2), [`all`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L3), [`setText`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L4), [`esc`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L8) | Find page elements, update text and escape content destined for markup. File names, captions and user labels are data. |
| [`time`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L9), [`pct`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L10), [`ratio`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L11), [`active`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L18), [`done`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L19), [`videoSelected`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L20) | Format time, percentages and ratios and decide whether the current session and input selection enable a control. |
| [`call`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L21), [`toast`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L24), [`on`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L28), [`tab`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L29) | Call the native promise bridge, surface feedback, connect handlers and switch tabs. Native errors need a visible recovery path. |
| [`device`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L37), [`pick`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L44), [`select`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L62), [`group`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L76) | Populate input lists, select files and tracks, and group displayed observations. The UI submits IDs from the offered inventory. |
| [`renderExpressions`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L86), [`cssVar`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L126), [`wave`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L129) | Paint expression rows and the audio waveform using the current palette. A missing estimate and a measured zero are displayed differently. |
| [`applyTheme`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L140), [`displayProcessor`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L148), [`chooseProcessor`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L158), [`names`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L159) | Apply appearance and processor preferences, label the toolbar, list detected devices and submit one valid radio selection. Preserve an unavailable saved choice visibly until the user changes it. |
| [`statuses`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L188), [`drawOverlay`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L215), [`line`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L232) | Translate native states for display and draw overlay geometry on the displayed video. Coordinates must follow the fitted image. |
| [`inputFailure`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L233), [`update`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L239) | Surface input-specific recovery suggestions and reconcile a new snapshot with controls, live cards and completion state. |
| [`displayTable`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L323), [`captionLine`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L329), [`showPages`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L333), [`poll`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L353) | Format rows and caption lines, page through long lists and request updates. Revision-aware rendering avoids duplicating provisional text. |
| [`table`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L415), [`matchHTML`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L416), [`changeGame`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L422), [`ordinal`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L446), [`renderGame`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L450) | Present comparison tables, control the experimental meter, form ordinal labels and display the percentile with current evidence. Clear accessibility values when unavailable. |
| [`practiceRows`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L525), [`renderRef`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L537), [`dialog`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L551) | Present participant examples and validation status, and use the shared dialog for confirmation or structured inputs. The native layer rechecks every mutation. |
| [`gaugeVisible`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L574), [`smokePreview`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L581), [`shown`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L583), [`smokeLayout`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L596), [`smokeExpressions`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L607), [`smokeMeter`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L636), [`checkSmoke`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L655) | Exercise loading state, preview, visibility, arrangement, expression and meter display with controlled inputs, then combine completion assertions for the native test. |
| [`init`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/app.js#L669) | Fetch the initial state, restore saved settings, populate model and input controls and enable the optional smoke sequence. Event handlers in this file implement the transitions discussed above. |

### [ui/icons.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/icons.js)

| Source entry | Behavior and rationale |
| --- | --- |
| [`glyph`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/icons.js#L34) | Return consistent inline SVG glyphs from the app's own icon set, avoiding network requests and platform-specific font symbols. |

### [ui/layout.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js)

| Source entry | Behavior and rationale |
| --- | --- |
| [`setupCardLayout`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L5), [`byId`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L7), [`visible`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L17), [`snapshot`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L18) | Initialize the editor, resolve visible cards and snapshot the current order. Cancel must have a stable starting layout. |
| [`announce`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L22), [`apply`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L23), [`refresh`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L28) | Announce changes to assistive technology, apply the chosen order and update movement controls after each operation. |
| [`move`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L42), [`step`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L54), [`edit`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L105), [`cancel`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L125) | Move a card or step it with keyboard-friendly controls, enter editing and restore the snapshot when canceled. |
| [`beginDrag`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L161), [`updateTarget`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L173), [`scrollDrag`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L198), [`finishDrag`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/layout.js#L208) | Capture the dragged card, compute a drop target, scroll near edges and finish or unwind the interaction. Persist only a deliberate save. |

### [ui/models.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js)

| Source entry | Behavior and rationale |
| --- | --- |
| [`setupModels`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L4), [`byId`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L5), [`busy`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L18), [`selected`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L19), [`enabled`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L20), [`sizeText`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L21) | Establish the local UI controller, find elements, query busy and selection state, derive enabled tracks and format transfer sizes. |
| [`find`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L41), [`render`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L51), [`request`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L98), [`schedule`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L131), [`setSession`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/models.js#L136) | Find a model row, render action and progress states, request updates, schedule status refreshes and lock edits during sessions. The background job remains native. |

### [ui/portrait.js](https://github.com/LeEz1219/Lie2Me/blob/main/ui/portrait.js)

| Source entry | Behavior and rationale |
| --- | --- |
| [`portrait`](https://github.com/LeEz1219/Lie2Me/blob/main/ui/portrait.js#L11) | Draw the audio-only waveform or hide the canvas when the static illustration or video should be visible. No camera image is needed for this view. |

### [packaging/bootstrap-inference.py](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py)

| Source entry | Behavior and rationale |
| --- | --- |
| [`download`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py#L64), [`import_library`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py#L76) | Fetch digest-pinned native artifacts and build an MSVC import library from exported symbol names. Preserve decorated names for C++ linking. |
| [`install_wheels`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py#L89), [`install_ggml`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py#L105), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bootstrap-inference.py#L136) | Extract only the needed wheel libraries, build the correct ggml backend set, check the host and stage the native SDK. Python is a build tool only. |

### [packaging/build-native.py](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-native.py)

| Source entry | Behavior and rationale |
| --- | --- |
| [`run`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-native.py#L16), [`smoke`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-native.py#L21), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/build-native.py#L35) | Run commands fail-fast, generate a synthetic movie and test the installed app with an isolated profile. The driver configures host dependencies, builds, tests and promotes a successful staging directory. |

### [packaging/bundle-macos.py](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py)

| Source entry | Behavior and rationale |
| --- | --- |
| [`inspect`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py#L15), [`otool`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py#L16) | Inspect arm64 load commands and install names, collecting external references and search paths from Mach-O binaries. |
| [`bundle`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py#L27), [`expand`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py#L39), [`resolve`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/bundle-macos.py#L42) | Traverse bundle dependencies, expand loader-relative names and resolve candidates. Relocate external libraries, validate closure and ad hoc sign the development bundle. |

### [packaging/collect-models.py](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/collect-models.py)

| Source entry | Behavior and rationale |
| --- | --- |
| [`matches`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/collect-models.py#L17) | Check size and streaming SHA-256 before accepting an asset. An identically named publisher update may represent a different revision. |
| [`collect`](https://github.com/LeEz1219/Lie2Me/blob/main/packaging/collect-models.py#L27) | Resolve only canonical pack identifiers from a local profile, preflight the requested files, verify staged copies and create absent assets by hard link. Existing files, practice examples and other profile data stay untouched. |

### [tools/benchmark.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`parse`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L14), [`score`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L62), [`measure`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L103) | Parse the evaluation manifest, score the returned data and derive per-run measurements. Keep correctness and throughput separate for comparisons. |
| [`TempReport::TempReport`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L154), [`TempReport::~TempReport`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L161), [`run`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L168) | Create a temporary report per invocation, launch the requested analysis and clean up after parsing. Reusing an earlier report could falsely turn a failed run into a success. |
| [`pct`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L197), [`render`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L199), [`ok`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L256), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/benchmark.cpp#L271) | Format metrics, check acceptance gates and drive the benchmark. Treat a missing denominator explicitly when interpreting percentages. |

### [tools/compare_decoders.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`fail`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L15), [`child`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L22), [`audio`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L34) | Surface child failures and run controlled synthetic speech through the recognition pipeline. Comparing text with known prompts tests more than model loading. |
| [`frames`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L91), [`label`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L138), [`visual`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L154), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/compare_decoders.cpp#L237) | Prepare input frames and labels and drive visual decoding comparisons. Identical inputs let search strategies be compared independently of capture. |

### [tools/evaluate_events.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`seconds`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L11), [`label`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L17), [`group`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L23), [`match`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L38) | Validate time units and labels, group compatible events and pair predictions with references one to one. Repeated detections must not all earn credit for one reference. |
| [`metrics`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L67), [`evaluate`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L82), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/evaluate_events.cpp#L133) | Calculate event metrics, evaluate the input sets and produce the CLI result. The chosen time tolerance belongs with every reported score. |

### [tools/prepare_attention.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tools/prepare_attention.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/prepare_attention.cpp#L4) | Convert the verified visual decoder byte range into the inference format. This command-line entry point lets setup reuse the application's converter. |

### [tools/prepare_fmae.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tools/prepare_fmae.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tools/prepare_fmae.cpp#L4) | Convert a verified expression checkpoint through the same implementation that the desktop updater uses. Identical output digests protect parity. |

### [tests/test_audio.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L20), [`tone`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L24), [`test_measurements`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L31), [`test_segmenter`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L48) | Generate controlled tones and assert level, pitch and phrase boundary behavior, including interrupted or discontinuous audio. |
| [`fixture`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L93), [`test_models`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L124), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_audio.cpp#L175) | Synthesize speech where FFmpeg supports it and check activity, decoder startup, processor policy and available transcripts. Check the log for an optional speech skip. |

### [tests/test_capture.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_capture.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`rejects`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_capture.cpp#L10), [`syntheticPipe`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_capture.cpp#L21), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_capture.cpp#L49) | Verify device parsing and selection errors for both desktop drivers. Under Qt, exercise video and audio subprocess pipes with synthetic streams. |

### [tests/test_core.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`Temp::Temp`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L15), [`Temp::~Temp`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L16), [`desktopSettings`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L21) | Use a temporary directory to test independent setting changes and invalid values without touching a real profile. |
| [`weights`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L79), [`game`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L99), [`channelLimits`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L170), [`session`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L215), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_core.cpp#L325) | Check weight handling, meter behavior, bounded queues and a synthetic end-to-end session, including cancellation. |

### [tests/test_export.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_export.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_export.cpp#L7), [`test`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_export.cpp#L10), [`testExpressions`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_export.cpp#L89), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_export.cpp#L122) | Build report fixtures and check serialization, escaping, caption output and expression summaries. Platform-specific permission checks cover POSIX outputs. |

### [tests/test_fmae.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_fmae.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`reference`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_fmae.cpp#L18), [`realtime`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_fmae.cpp#L44), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_fmae.cpp#L72) | Compare two deterministic inputs with independent reference logits and exercise reset and asynchronous delivery. Requested GPU class and actual result device are checked separately. |

### [tests/test_lips.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`expect`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L16), [`image`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L25), [`prefixProbabilities`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L35), [`phraseBoundary`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L74), [`mechanics`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L107) | Make controlled images, compare prefix probabilities, exercise phrase boundaries and validate alignment mechanics independently of the large model. |
| [`realModels`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L164), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_lips.cpp#L256) | Exercise installed visual weights where available. The small checks still run on a source-only checkout. |

### [tests/test_media.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L8), [`near`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L12), [`TempFolder::TempFolder`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L19), [`TempFolder::~TempFolder`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L20), [`TempFolder::generate`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L24), [`Capture::run`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L38) | Own a temporary recording directory, generate controlled inputs, collect both streams and compare measurements with tolerances. |
| [`cadence`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L56), [`discontinuities`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L87), [`rotation`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L117), [`sharedFrames`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L137), [`simulatedLive`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L162) | Cover cadence, timestamp jumps, rotation, shared buffer lifetimes and synthetic real-time delivery. This suite targets the Linux path. |
| [`captureFailures`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L192), [`RestorePath::~RestorePath`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L211), [`negotiation`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L251), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_media.cpp#L274) | Force capture failures and format negotiation scenarios, restoring the overridden search path even on scope exit. |

### [tests/test_models.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`waitForJob`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L10), [`Scratch::Scratch`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L22), [`Scratch::~Scratch`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L23), [`rejected`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L28), [`testTransfer`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L34), [`start`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L54) | Poll bounded test jobs, isolate pack storage and assert rejected actions. These helpers make asynchronous state transitions testable. |
| [`expressionMetadata`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L58), [`testExpressionCatalog`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L66) | Exercise failed transfer cleanup and controlled expression metadata, including incompatible changes and unchanged weights. |
| [`testCatalog`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L112), [`testProfile`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L148), [`testRepair`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L200), [`testLegacyVision`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L237) | Validate catalogue expansion, profile choices, repair and migration of older vision packs. Check selection persistence across manager instances. |
| [`testDecoderRepair`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L274), [`testExpressionDownload`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L301), [`testDownload`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L359), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_models.cpp#L425) | Verify decoder and expression restoration, cancellation, retry and update behavior with injected transfer responses. The available inventory controls heavyweight coverage. |

### [tests/test_reference.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L7), [`expect_error`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L11), [`Scratch::~Scratch`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L20), [`collect`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L26), [`test_profile`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L38), [`test_ties`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L105), [`test_persistence`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L133), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_reference.cpp#L170) | Build labeled windows in a scratch profile and check admission, ties, withheld sessions and persistence. Remove examples on teardown. |

### [tests/test_vision.cpp](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp)

| Source entry | Behavior and rationale |
| --- | --- |
| [`require`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L14), [`point`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L19), [`Fixture::Fixture`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L34), [`Fixture::position`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L48), [`Fixture::score`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L64), [`Fixture::run`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L67) | Create deterministic landmark fixtures and synthetic scores, then pass them through the measurement interface. Geometry bugs can be tested without a recorded person. |
| [`checkMeasurements`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L73), [`checkTracking`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L108), [`checkPoseCoverage`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L136), [`checkSignals`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L169), [`checkPan`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L197), [`checkExpressions`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L232), [`checkModels`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L279), [`main`](https://github.com/LeEz1219/Lie2Me/blob/main/tests/test_vision.cpp#L311) | Check measurement values, subject changes, pose coverage, signals, camera movement, expressions and optional installed model execution. These assertions do not measure population accuracy. |
