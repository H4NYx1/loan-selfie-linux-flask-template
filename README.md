# Linux Python Flask project: Loan Application Selfie Check with the FaceOnLive SDK

> Verify the applicant during an online loan application.

**Engine:** Recognition service, port 8092  
**Deployment:** On-premise Linux or Docker  
**Language:** Python  
**SDK repo:** [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux)

## How it works

```
Browser  ->  Backend (Python, :8000)  ->  FaceOnLive service (:8092)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Run it

1. Run `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it.
3. Run `REFERENCE_IMAGE=/path/to/reference.jpg uvicorn main:app --port 8000`.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8092` | Address of the on-premise service |
| `REFERENCE_IMAGE` | none | Reference photo for 1:1 compare |

## Troubleshooting

- **`REFERENCE_IMAGE` error.** Point it at a readable reference photo before the backend starts.
- **License rejected in Docker.** The machine code changes between environments. Request the key for the code of the environment you deploy in.

## Files

- `main.py`
- `sdk_client.py`
- `requirements.txt`

## About the use case

Lenders combine a selfie match with document checks. Store the liveness and match scores with the application.

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
