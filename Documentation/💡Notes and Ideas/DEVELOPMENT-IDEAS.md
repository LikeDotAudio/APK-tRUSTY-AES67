# PLUGIN.AES67 development ideas

Directions that the code and history show. Work items are only in the monorepo `roadmap.htm`; the code cites `ROAD-3437`, `ROAD-3452`, `ROAD-3478`, `ROAD-3494` and `ROAD-3535`.

- **Keep the function, change the structure.** The design follows aes67-linux-daemon but moves clock and resampling to user space.
- **One reader for each wire format.** SDP, SAP, PTP and RTSP parsing comes from the shared `apkaudio_ravenna` crate.
- **Versioned things.** The API is under `/api/v1/` and the settings file has a `schema`.
- **One table.** All tables on the pages are APKTable, vendored and checked for equality with the shared copy.
- **Self-description.** `ui_path` is carried for an application to find the pages; no code reads it yet.
