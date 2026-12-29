# A professional automation script to schedule and run system tasks or functions.
import schedule00
import time
import os

def backup_files():
    print(f"📁 [{time.ctime()}] Starting automated backup...")
    # Add your backup logic here (e.g., shutil.copy)

def system_cleanup():
    print(f"🧹 [{time.ctime()}] Running temporary file cleanup...")
    # Add your cleanup logic here

# Task Scheduling
schedule.every().day.at("00:00").do(backup_files)
schedule.every(1).hours.do(system_cleanup)

if __name__ == "__main__":
    print("🚀 Task Scheduler is active. Press Ctrl+C to stop.")
    while True:
        schedule.run_pending()
        time.sleep(1)
