# Intent Classifier Model

This demo trains a text classifier on five examples and serves predictions with Flask. The possible labels are `greeting`, `question`, `complaint` and `praise`.

## Run locally

From the repository root, create a virtual environment and train the model before starting Flask. The app loads `model/artifacts/intent_model.pkl` at startup.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python model/train.py
python -m flask --app app run --host 127.0.0.1 --port 6000
```

## Check the API

In a second terminal, check that the app is running.

```sh
curl -sS http://127.0.0.1:6000/health
```

Expected response

```json
{"status":"ok"}
```

Send a JSON object with a string in the `text` field.

```sh
curl -sS http://127.0.0.1:6000/predict \
  -H 'Content-Type: application/json' \
  -d '{"text":"cancel my subscription"}'
```

Example response

```json
{"intent":"complaint"}
```

The endpoint returns only the predicted label. This example uses a training phrase, so it does not measure performance on new text.
