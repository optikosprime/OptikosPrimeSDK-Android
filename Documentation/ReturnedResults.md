# Android returned results, saved JSON, and localized presentation

This contract applies to Android SDK 0.1.0-beta.7 and later. Upgrade the native SDK binary before using these APIs. The JSON schema is [result.schema.json](result.schema.json). Store SDK-exported JSON, not the cloud API response or localized text.

## Completion contract

`OptikosPrimeOutcome` has status `completed`, `cancelled`, or `failed`. Only completed outcomes have a non-null `result`; only failed outcomes have a non-null `error` (`OptikosPrimeException`, with a stable error code). A completed result can be inconclusive. Completion does not mean normal vision.

`OptikosPrimeResult` is an immutable Kotlin class with Java getters. JSON export contains the result only, not the outcome wrapper. Kotlin/Java and iOS use the same version 2 schema and field meanings.

| Field | Meaning |
| --- | --- |
| `schemaVersion` | Exported format version, currently 2. Separate from SDK release version. |
| `measurementID` | Measurement identifier; not a localized display string. |
| `leftEye`, `rightEye` | Original camera probabilities and optional measurement ranges, retained after questionnaire evaluation. |
| `left`, `right` | Ordered arrays of recorded final assessments for each eye. |
| `results` | Recorded overall assessment array. For newly evaluated tests, deduplicated union with inconclusive removed when another assessment exists, and normal removed when a finding exists. |
| `questionnaire` | Derived questionnaire assessment. Omitted when not answered; typed API returns `.notAnswered`. |
| `questionnaireAnswers` | Recorded answers, when known. Every individual answer is optional when reading historical records. |
| `questionnaireVersion` | Version of completed questionnaire semantics, currently 1. Absent for legacy or uncompleted questionnaires. |
| `woreGlassesOrContactLenses` | Whether eyewear was worn during capture; absent when unknown. |

Each eye object has numeric `hyperopia`, `myopia`, `astigmatism`, `inconclusive`, and `normal` probabilities, and optional `unmeasurableRangeMinimum` / `unmeasurableRangeMaximum` diopter values. These probabilities are not a prescription. Do not infer that final questionnaire assessments must match the original camera probabilities.

Assessment objects contain only `type`: `myopia`, `hyperopia`, `astigmatism`, `normal`, `presbyopia`, or `inconclusive`. Do not persist Java enum ordinals. Questionnaire values are `notAnswered`, `normal`, `myopia`, `hyperopia`, `astigmatism`, `presbyopia`. JSON uses names, never raw integers.

For a newly completed questionnaire, the SDK stores all four answers and the supplied age flag, evaluates them once, and applies that assessment to both eyes. Camera-only tests retain the supplied age flag but omit the unanswered four questions. `isOlderThan43` describes the host-supplied value at measurement time; the SDK does not ask for a birth date or update it when viewing old results. Eyewear remains a separate capture-context field.

`false` is an explicit answer. Missing or null means unknown, not false. The SDK exports missing optional values by omitting keys. No answers can be recovered from old JSON that saved only the questionnaire assessment.

## JSON example

An inconclusive camera measurement followed by a myopia questionnaire result:

```json
{
  "schemaVersion": 2,
  "measurementID": "example-measurement",
  "leftEye": { "hyperopia": 0, "myopia": 0, "astigmatism": 0, "inconclusive": 1, "normal": 0 },
  "rightEye": { "hyperopia": 0, "myopia": 0, "astigmatism": 0, "inconclusive": 1, "normal": 0 },
  "left": [{ "type": "myopia" }],
  "right": [{ "type": "myopia" }],
  "results": [{ "type": "myopia" }],
  "questionnaire": "myopia",
  "questionnaireVersion": 1,
  "questionnaireAnswers": {
    "hasHeadache": true,
    "hasEyeStrain": false,
    "canSeeFar": false,
    "canSeeNear": true,
    "isOlderThan43": false
  },
  "woreGlassesOrContactLenses": false
}
```

No images, videos, birth date, localized strings, `isNormal`, `isInconclusive`, or deprecated `conclusion` are exported. `isNormal` means the overall array contains exactly one normal assessment. `isInconclusive` means the overall array is empty or contains only inconclusive assessments. Neither means that every eye has the same assessment.

## Save and display in Kotlin / Compose

```kotlin
val json = result.json() // persist these bytes as UTF-8 text
val restored = OptikosPrimeResult.fromJson(json)

// Call inside a composable, after local SDK initialization.
OptikosPrimeSavedResults(
    resultJSON = json,
    onFinished = { /* dismiss your presentation */ },
    onFailure = { error -> /* handle error.code */ },
    style = OptikosPrimeStyle.Red,
)

// Or build your own UI with the same SDK copy and your current localized Context.
val content = restored.localizedContent(context)
titleView.text = content.title
messageView.text = content.message
```

`OptikosPrimeSavedResults` accepts any `OptikosPrimeStyle` and optional `OptikosPrimeText` action overrides. The existing `OptikosPrimeResults(result, ...)` also displays a restored typed result. Saved-result screens show Finish and do not start camera capture, network requests, a questionnaire, retry, or assessment evaluation. The host owns presentation and dismissal.

The saved JSON API accepts SDK-exported JSON, not raw cloud prediction JSON. Unsupported or malformed data goes to `onFailure` with `invalidResult` (1006). Missing/invalid local SDK initialization produces its corresponding license/session error. The screen retains the SDK's existing license/session gate.

## Java / Android Views

```java
String json = result.json();
OptikosPrimeResult restored = OptikosPrimeResult.fromJson(json);
try {
    OptikosPrimeResultContent content = restored.localizedContent(this);
    titleView.setText(content.getTitle());
    messageView.setText(content.getMessage());

    ComposeView view = OptikosPrimeResultScreens.createView(
        this, json,
        () -> finish(),
        error -> showError(error),
        OptikosPrimeStyle.Companion.getRed()
    );
    setContentView(view);
} catch (OptikosPrimeException error) {
    showError(error);
}
```

Use a lifecycle-owning Activity (for example ComponentActivity) or Fragment view tree and the Activity's themed Context. The factory sets `DisposeOnViewTreeLifecycleDestroyed`. The overload without a style uses the standard theme. The factory validates/decodes immediately and throws `OptikosPrimeException` on failure; the callback handles later screen/session failures. `OptikosPrimeResultScreens.localizedContent(context, json)` is the JSON-to-content convenience method.

`OptikosPrimeResult.fromJson` itself does not require initialization and throws `IllegalArgumentException` (including serialization errors) for unsupported/malformed JSON. Catch that separately when restoring external data. The presentation convenience APIs normalize decode errors to `invalidResult`.

| Returned property | Kotlin / Java representation |
| --- | --- |
| `measurementID` | `String` / `getMeasurementID()` |
| `leftEye`, `rightEye` | `OptikosPrimeEyeResult` / `getLeftEye()`, `getRightEye()` |
| Eye probabilities | `Double` / primitive `double` getters |
| Optional range bounds | `Double?` / nullable boxed `Double` |
| `left`, `right`, `results` | Read-only `List<OptikosPrimeAssessment>`; unmodifiable Java lists |
| `schemaVersion` | `Int` / primitive `int` |
| `questionnaire` | `OptikosPrimeQuestionResult` enum |
| `questionnaireVersion` | `Int?` / nullable boxed `Integer` |
| `woreGlassesOrContactLenses` | `Boolean?` / nullable boxed `Boolean` |
| `questionnaireAnswers` | Nullable `OptikosPrimeRecordedAnswers` |
| All five recorded answers | `Boolean?` / nullable boxed `Boolean`, via `getHasHeadache()`, `getHasEyeStrain()`, `getCanSeeFar()`, `getCanSeeNear()`, `isOlderThan43()` |
| `isNormal`, `isInconclusive` | Boolean derived flags / `isNormal()`, `isInconclusive()` |
| `OptikosPrimeResultContent` | Immutable class with Java getters; optional copy properties are nullable `String` |
| `OptikosPrimeAssessmentContent` | Immutable `type`, `title`, `subtitle` values and corresponding getters |

Check nullable boxed Booleans before unboxing. Null means unknown. For example, `Boolean.TRUE.equals(answer)` tests for yes, but use an explicit null branch if the UI must distinguish unknown from no. `OptikosPrimeQuestionAnswers` still requires all five booleans for new evaluation/submission; returned `OptikosPrimeRecordedAnswers` tolerates missing historical values.

## Localized content contract

`localizedContent(context)` and `OptikosPrimeResultScreens.localizedContent(context, json)` return a fresh `OptikosPrimeResultContent` snapshot:

| Property | Meaning |
| --- | --- |
| `title`, `message` | Overall saved-screen heading and body, including eyewear/questionnaire context |
| `recommendation` | Optional recommendation/disclaimer; display when present |
| `explanationTitle`, `explanation` | Optional normal-result range explanation. The explanation refers to the red range diagram; display it only alongside a corresponding diagram using the saved eye ranges. The SDK screen prefers a complete left-eye range, then a complete right-eye range, otherwise 0–0. Never combine partial endpoints from different eyes. |
| `prescriptionWarningTitle`, `prescriptionWarningMessage` | Optional eyewear warning; display when present |
| `leftEyeTitle`, `rightEyeTitle` | Localized eye labels |
| `assessments`, `left`, `right` | Overall and per-eye assessment content, each with stable type and contextual localized title/subtitle |

All assessment entries are returned for custom layouts, even when the SDK screen suppresses a redundant card. The SDK screen may have a different layout; its copy comes from the same selection logic and resources. Plain assessment `title`/`subtitle` remain available but do not include all result context; prefer the content API for custom screens.

The language follows the supplied Android Context's resource configuration and the SDK's bundled translations (English, Danish, Italian, Dutch, Swedish), with English fallback. Pass the Activity's current localized Context; recreate content after locale/configuration changes. No remote translation service is used. Recreate content on presentation or language changes. Do not persist or copy the strings. Updating the app to a newer SDK updates wording for historical results without changing their stored assessments. A content snapshot does not update itself.

Restoring/exporting data requires no initialization. Both presentation methods require local SDK initialization and license validation. The screen also retains its existing session/license gate. Custom content does not retain the supplied Context. No expiration is invented when the license omits `exp`.

### Explicit language for custom UI

Use the overload with `language` to select translations independently of the supplied Context's language:

```kotlin
val content = restored.localizedContent(context, language = "da-DK")
val fromJson = OptikosPrimeResultScreens.localizedContent(context, savedJson, language = "nl")
```

Java:

```java
OptikosPrimeResultContent content = restored.localizedContent(context, "da-DK");
OptikosPrimeResultContent fromJson = OptikosPrimeResultScreens.localizedContent(context, savedJson, "nl");
```

Language identifiers are BCP-47 tags: `en`, `da`, `it`, `nl`, `sv`, or regional variants such as `da-DK`. Underscore variants such as `da_DK` are also accepted. Regional variants use the matching bundled base language. Unsupported or empty identifiers fall back to English, even when the host app uses another supported language. All strings in the returned snapshot use the requested language, including contextual assessment titles/subtitles, recommendations, explanations, and eye labels.

The overload without `language` retains its existing app/Context-language behavior. Explicit selection is scoped to this call: it does not change app settings, other requests, stored JSON, historical assessments, or the language of SDK-owned screens. It uses local bundled resources and retains local initialization/license checks. No network request is made.

### Explicit language for saved screens

```kotlin
OptikosPrimeSavedResults(savedJson, language = "da-DK", onFinished = { }, onFailure = { error -> }, style = OptikosPrimeStyle.Red)
val view = OptikosPrimeResultScreens.createView(context, savedJson, "nl", Runnable { }, { error -> }, OptikosPrimeStyle.Red)
```

Java uses the same `createView(context, json, language, onFinished, onFailure, style)` overload. Host-provided `OptikosPrimeText` overrides remain verbatim.

The same supported languages, regional matching, and English fallback described above apply. Language selection covers SDK result copy, eye/assessment cards, Finish, and chart labels, for both default and red styles. It remains scoped to the screen throughout rendering; it does not change the host app language or other screens. Existing overloads keep their previous language behavior. Saved JSON and historical assessments are unchanged, and local license validation remains active.

### Package all SDK languages for offline selection

Explicit language selection uses local Android resources. In the host **application** module, disable App Bundle language splitting so a Play-installed app includes every SDK translation:

```kotlin
android {
    bundle { language { enableSplit = false } }
}
```

Do not filter out `en`, `da`, `it`, `nl`, or `sv` with host `resourceConfigurations`/`resConfigs`. SDK language APIs cannot restore resources removed by the host build. Both sample apps apply this setting; the library AAR cannot configure the consuming app's bundle. Verify language changes in the Play/bundle-installed build as well as debug APKs.

## Compatibility policy

- Records without `schemaVersion` are treated as legacy version 1. Existing saved assessment arrays are preserved. Only absent legacy arrays are reconstructed using the saved questionnaire assessment or camera probabilities. Legacy coarse `conclusion` is not authoritative.
- Version 2 requires `left`, `right`, and `results`. They are restored exactly, including order; the decoder does not reevaluate answers or recompute the overall array. Exporting a restored legacy record produces version 2.
- Adding an optional question is additive. Old records keep its answer unknown. New submission validation can require it without making old saved records unreadable. A changed question meaning must use a new field identifier and questionnaire semantic version.
- Unknown object fields are accepted but not retained on decode/re-encode. Hosts needing lossless archival should keep the original JSON bytes, especially if older apps can read newer records.
- Unsupported schema versions, unknown assessment codes, wrong field types, and missing required fields throw decoding errors. They are never silently converted into normal results. Preserve the original data and show an unavailable/update-required state in the host.
- Existing SDKs can ignore added JSON fields but cannot be retroactively taught future assessment codes. Prefer additive changes; introduce a schema version for incompatible structure changes.
- Text corrections require no JSON migration. Changes to evaluation rules apply to new evaluations only. Do not reinterpret old answers just to display a result.
- Decoding is structural, not authenticity verification. Persist the SDK's original output; modifying assessment arrays can produce inconsistent records. The local SDK license validates SDK access, not the provenance of saved JSON.

## Automated contract validation

The source project includes `Tests/ResultSchema/test_result_schema.py`. It runs the actual Kotlin encoder, checks 43 generated exports against this schema, validates this documentation example, and checks malformed-data rejection. Run it with `--ios-schema` to verify the schemas match and `--public-docs` to include the distribution documentation. The standard Gradle unit suite additionally covers saved-result compatibility, localized content, licensing, and UI behavior. No schema validator is included in the shipping SDK.

Android also validates finite camera probabilities in 0…1 and ordered range bounds when constructing eye models. These existing domain checks are stricter than the shared schema, which describes structural interchange. Schema acceptance alone does not guarantee every platform will accept arbitrary hand-edited data; save the original SDK output.
