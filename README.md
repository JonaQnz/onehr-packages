# OnEHR Form Packages

Form packages for [OnEHR](https://github.com/JonaQnz/OnEHR), the visual form builder and clinical runtime for openEHR.

A package is one JSON file in `submissions/`. It contains a form with its sections, openEHR templates, stored queries, widgets, scripts and code lists. The files are checked on every push and pull request.

> [!IMPORTANT]
> The packages are examples without clinical approval. Have content, score rules and answer options reviewed by qualified staff before use.

## Packages

| Package | Version | Content |
| --- | --- | --- |
| **Admission** | | |
| Stationäre Aufnahme | 1.0.0 | Clinical example that combines allergies, medication, social history, vital signs, pain and care assessment |
| **History** | | |
| Allergien und Unverträglichkeiten | 1.0.0 | Trigger, reaction and state of clarification |
| Medikationsanamnese | 1.0.0 | Medication actually taken, with schedule and source of information |
| Operationen und Eingriffe | 1.0.0 | Previous procedures with body site, implants and complications |
| Familienanamnese | 1.0.0 | Conditions by relationship and side of the family |
| Sozialanamnese | 1.0.0 | Living situation, care, occupation, tobacco and alcohol |
| **Observations over time** | | |
| Vitalzeichen | 1.0.0 | Vital signs with NEWS2, BMI and charts |
| Schmerzerfassung | 1.0.0 | Pain at rest and under strain, measures and effect |
| Schlafprotokoll | 1.0.0 | Sleep across midnight, waking phases and recovery |
| **Care and rehabilitation** | | |
| Pflege-Assessment | 1.0.0 | Barthel index, fall risk factors and aids |
| Trinkprotokoll | 1.0.0 | Fluid intake with calculated total |
| Mobilitätsverlauf | 1.0.0 | Walking distance, assistance and next goal |
| **Overview** | | |
| Kurzübersicht | 1.0.0 | Diagnoses, allergies, medication and procedures on one page, read-only |

All forms are in German. The packages contain no patient data.

## Installation

The packages are included in the Hub of OnEHR. To import a file from this repository:

1. Download it from `submissions/`.
2. Extract the value of `bundle` into a file of its own:

   ```bash
   node -e "const s=JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'));process.stdout.write(JSON.stringify(s.bundle))" submissions/org.onehr.schmerz-1.0.0.json > schmerz.json
   ```

3. In OnEHR, open **Formulare → Import Form** and select the file.
4. Check the preview, import, and publish the form sections before the form.

The import needs a connected EHRbase with permission to upload templates and stored queries. Existing definitions are never overwritten. The [package guide](https://github.com/JonaQnz/OnEHR/blob/develop/docs/form-bundles.md) describes the format and rules.

## Contributing

1. In OnEHR, open the export of your form and choose **Für den Hub vorbereiten**.
2. Add the downloaded file to `submissions/`, one file per version.
3. Run `node build.mjs` with Node.js 22 and open a pull request.

Check origin, usage rights, scripts and queries before submitting. Submissions must not contain credentials or patient data. They are visible as soon as the pull request is opened.

## License

The packages are licensed under the [MIT License](LICENSE), like OnEHR itself. International openEHR archetypes used in the templates remain under CC BY-SA; the [NOTICE of OnEHR](https://github.com/JonaQnz/OnEHR/blob/main/NOTICE) names them.
