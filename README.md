# Age check with liveness, ID reader .NET version

Confirms a live person is present before an age-gated sale. This is the ID reader .NET version, written in C#.

Liveness only, one capture. Only a pass or fail goes back to the app.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Feel free to copy any of this into your own project.
