# 🍯 My Raspberry Pi Honeypot

### I turned my Raspberry Pi into a trap for hackers.

![Global Threat Map](https://github.com/AswathyAln/my-honeypot/raw/main/dashboard-map.jpg)

## 📖 What is this?
This project is a **Cyber Deception System** (a Honeypot). 

I set up a fake server that *looks* like a vulnerable Linux computer. When hackers try to break in, they aren't actually accessing my real system—they are trapped inside a digital "cage."

While they are busy trying to hack the cage, my system secretly records:
* 🕵️‍♂️ **Who they are** (IP Address).
* 🌍 **Where they are** (Country/City).
* ⌨️ **What they type** (Passwords & Commands).

## 🛠️ The Tech Stack (How I built it)
I didn't just install a program; I built a data pipeline using **Docker Containers**.

* **The Trap (Cowrie):** A fake SSH terminal that lets attackers "log in" and type commands.
* **The Mailman (Promtail):** Watches the trap's logs and ships them instantly to the database.
* **The Database (Loki):** Stores the logs efficiently (optimized for Raspberry Pi).
* **The Dashboard (Grafana):** A live control center that maps attacks in real-time.

![Infrastructure](https://github.com/AswathyAln/my-honeypot/raw/main/docker-infrastructure.png)

## ⚡ How the Data Flows
1. An attacker connects to my Pi on port `2222`.
2. **Cowrie** records the session as a JSON file.
3. **Grafana** reads that file and asks: *"Where is this IP from?"*
4. A red dot appears instantly on the map.

## 🔎 Evidence & Forensics
Here is the system parsing raw attack data into usable intelligence. You can see the Source IP, the Country Code (RU), and the message all being extracted automatically.

![Log Analysis](https://github.com/AswathyAln/my-honeypot/raw/main/log-parsing.png)

## 🚀 How to Run This
If you have Docker installed, you can run my exact setup:

```bash
# 1. Clone this repo
git clone [https://github.com/AswathyAln/my-honeypot.git](https://github.com/AswathyAln/my-honeypot.git)

# 2. Start the trap
cd my-honeypot
docker compose up -d
