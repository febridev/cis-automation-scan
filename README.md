# CIS Automation Scan

An automated security auditing tool designed to verify database configurations against **CIS (Center for Internet Security) Benchmarks**. This project provides a collection of BASH scripts to automate the identification of security risks and compliance gaps.

> **Current Status**: Production-ready for **MySQL 8.0 Enterprise**.  
> **Roadmap**: Support for PostgreSQL and SQL Server is under development.

## 🚀 Features

- **Automated Auditing**: Runs complex security checks in seconds.
- **Detailed Logging**: Generates timestamped log files with specific findings for every recommendation.
- **Evidence Collection**: Captures raw command output to justify PASSED/FAILED statuses.
- **Compliance Summary**: Provides a clear tally of passed, failed, and manual checks at the end of each run.
- **Sandbox Detection**: Automatically identifies if services are running in Docker, Systemd, or Chroot environments.

## 📊 Benchmark Coverage (MySQL 8.0)

| Script | CIS Section | Description |
| :--- | :--- | :--- |
| `mysql_cis_rec1.sh` | Section 1 | Operating System Level Security |
| `mysql_cis_rec2.sh` | Section 2 | Installation and Patching |
| `mysql_cis_rec3.sh` | Section 3 | File System Permissions |
| `mysql_cis_rec4.sh` | Section 4 | General Database Configuration |
| `mysql_cis_rec6.sh` | Section 6 | Auditing and Logging |
| `mysql_cis_rec7.sh` | Section 7 | Authentication & Authorization |
| `mysql_cis_rec8.sh` | Section 8 | Network Security |
| `mysql_cis_rec9.sh` | Section 9 | Replication Security |

## 🛠 Prerequisites

Ensure the following tools are installed on the audit machine:
- `bash` (version 4.0+)
- `mysql-client`
- `sed`, `awk`, `grep`
- `find`
- `df`, `ps`

## ⚙️ Configuration

Open the desired script and update the database credentials in the configuration section:

```bash
# Database Credentials Configuration
DB_USER="your_user"
DB_PASS="your_password"
DB_HOST="127.0.0.1"
```

## 📖 Usage

1. **Make the scripts executable**:
   ```bash
   chmod +x mysql_cis_rec*.sh
   ```

2. **Run a specific section**:
   ```bash
   ./mysql_cis_rec1.sh
   ```

3. **Check the logs**:
   The audit will generate a log file named `cis_audit_section<N>_YYYY-MM-DD_HH-MM-SS.log` in the current directory.

## 🗺 Roadmap

- [x] MySQL 8.0 Enterprise Support
- [ ] PostgreSQL CIS Benchmark Automation
- [ ] SQL Server CIS Benchmark Automation
- [ ] Unified Audit Dispatcher (Single command to run all checks)
- [ ] JSON/HTML Report Generation

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---
**Disclaimer**: This tool is provided "as is". Always run security audits in a staging or development environment before executing them on production systems.
