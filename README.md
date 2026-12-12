# In-store refund check (ID reader Python, Python)

A small ID reader Python project (Python) for this. Checks the customer before a cash refund over a limit.

Till staff capture a face and match it to the loyalty photo for refunds above the threshold.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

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

## A few caveats

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Happy to take fixes — open an issue if something looks off.
