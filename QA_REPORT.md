# AI Connect QA Test Matrix

| ID | Area | Scenario | Expected | Status |
|----|------|----------|----------|--------|
| TC-01 | Site Key | Missing `data-site-key` | Console warning; no free answers | Documented |
| TC-02 | Free Tier | Valid `tpk_...` without wallet | Up to 3 free answers / 24h | Needs live key |
| TC-03 | Approval | `approval="ask"` on `<aiconnect-chat>` | Approve/Decline card; 500ms click guard | Ready |
| TC-04 | MCP/Tools | Unknown tool throws error | Model receives `Tool error:` and continues | Ready |
| TC-05 | CSP | Missing `ws://127.0.0.1:47760-47769` | Android local connection blocked | Risk note |
