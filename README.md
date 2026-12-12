# property viewing check for ID reader Python

A small ID reader Python project (Python) for this. Verifies a prospect before an unaccompanied viewing.

The prospect verifies a selfie in the app, which unlocks the smart lock for the slot.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Running it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Related

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

This is example code, not production. Tune the thresholds before shipping.
