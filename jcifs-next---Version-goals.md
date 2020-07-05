Features:
- SMB3 encryption support

Idiosyncracies to fix:
- #219 canWrite() returns false on share level
- #196 cannot represent spaces and other special chars as no URL encoding used, require URL encoding
- #220 no longer require trailing slashes on directory URLs
- Unify access constant usage: #223

