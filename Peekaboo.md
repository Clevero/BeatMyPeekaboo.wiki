## Logs 

- journalctl -u cuckoosandbox.service
  - Running and analysing the attachment
- journalctl -u peekaboo.service
  - Communication to cuckoo via API
  - Evaluation of the returning analysis
  - Communication to Amvis
- journalctl -u cuckooapi.service
- journalctl -u cuckoohttpd.service