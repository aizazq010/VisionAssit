# Model file and licensing

The Android application expects a TensorFlow Lite model at:

`app/src/main/assets/yolov8n.tflite`

That binary is intentionally not included in this repository. The supplied Android project archive did not establish the exact origin, conversion history, or redistribution permission for this particular `.tflite` file. A model name or file extension is not sufficient evidence of licensing rights.

## Before adding a model

1. Record the exact upstream model repository and version.
2. Record whether the file was exported from an official checkpoint or obtained from another publisher.
3. Read the licence and any additional terms that apply to the checkpoint, conversion tools, and exported file.
4. Confirm that redistribution and the intended commercial/non-commercial use are permitted.
5. Add the required attribution and licence notices.

Ultralytics publishes model and software licensing information under AGPL-3.0 and Enterprise licensing options. Do not assume that a model exported from an Ultralytics checkpoint can be redistributed under a permissive project licence. Review the current upstream terms for the exact model and use case before proceeding.

Once you have a model whose terms permit your use, place it at the path above. Do not commit it until its provenance and redistribution rights are documented.
