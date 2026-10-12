# micropg_lite

**RAM is a luxury these days. Our driver isn't.**

*Great since 2023. Keeping RAM Costs Low. Tremendously Low.*

<br>

### The [README.md](https://github.com/TimonW-Dev/micropg_lite#readme) contains the most important information. micropg_lite is documented in detail in this wiki.

> Use the navigation on the left side to call up the individual articles.

# Wiki Quick links
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/wiki/Example-list">✍️ Example List</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/wiki/Possible-Error-Causes">❌ Possible Error Causes</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/wiki/Contribution-Guide">🤝 Contribution Guide</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/wiki/Credits"> 📝 Credits</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/wiki/Changelog">🕒 Changelog</a></span>

# Other Quicklinks
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite#readme">ℹ️ README</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/tree/main/examples">📁 Example Files</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/releases">📰 Releases</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://github.com/TimonW-Dev/micropg_lite/issues">🚩 Issues</a></span>
- <span style="font-size: 20px; line-height: 1.2;"><a href="https://pypi.org/project/micropg-lite/">🌐 PyPi.org</a></span>


# 📊 Library Comparison

Compare the features and RAM usage of each driver to choose the right PostgreSQL library for your MicroPython project.

| Feature | [micropg](https://github.com/nakagami/micropg) | [micropg_lite](https://github.com/TimonW-Dev/micropg_lite) | [micropg_superlite](https://github.com/TimonW-Dev/micropg_superlite) |
|---|---|---|---|
| 💾 RAM usage¹ | 27,552 bytes (26.91 KiB)<br>Reference | 8,336 bytes (8.14 KiB)<br>70% less than `micropg` | 6,928 bytes (6.77 KiB)<br>75% less than `micropg`; 17% less than `micropg_lite` |
| 🔍 `SELECT` | ✅ Supported | ✅ Supported | ✅ Supported |
| ➕ `INSERT` | ✅ Supported | ✅ Supported | ✅ Supported |
| ✏️ `UPDATE` | ✅ Supported | ✅ Supported | ✅ Supported |
| 🗑️ `DELETE` | ✅ Supported | ✅ Supported | ✅ Supported |
| 🔐 Authentication | ✅ SCRAM-SHA-256, MD5 | ⚠️ SCRAM-SHA-256 only | ⚠️ SCRAM-SHA-256 only |
| ⚠️ Detailed error handling | ✅ Full | ⚠️ Reduced | ⚠️ Reduced |
| 🔒 SSL | ✅ Supported | ✅ Supported | ❌ Not supported |
| 💾 Manual commit | ✅ Supported | ✅ Supported | ❌ Not supported (forced autocommit) |
| ↩️ `ROLLBACK` | ✅ Supported | ✅ Supported | ❌ Not supported |
| 🗄️ Create/drop database | ✅ Supported | ✅ Supported | ❌ Not supported |
| 📦 Native `executemany` support | ✅ Supported | ❌ Not supported | ❌ Not supported |
| 📖 Source code readability | ✅ Readable, clear structure | ❌ Compact and optimized for RAM | ❌ Compact and optimized for RAM |

¹ RAM usage measured on a Raspberry Pi Pico W running MicroPython firmware 1.29.0. Actual usage may vary with the firmware build and measurement conditions.