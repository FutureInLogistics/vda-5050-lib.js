---
"vda-5050-lib": major
---

Use MQTT.js 5 to support `mqtt+unix:///path/to/mqtt.sock` broker URLs. The minimum Node.js version is now 16. The default MQTT protocol remains 3.1.1. A denied subscription now logs a warning and keeps its local handler for reconnect.
