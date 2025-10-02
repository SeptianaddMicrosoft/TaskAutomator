# TaskAutomator
Script Python yang otomatis menjalankan tugas harian seperti backup folder dan mengirim notifikasi email.
import os
import shutil
import smtplib
import yaml

def backup_folder(src, dst):
    if not os.path.exists(dst):
        os.makedirs(dst)
    for item in os.listdir(src):
        s = os.path.join(src, item)
        d = os.path.join(dst, item)
        if os.path.isdir(s):
            shutil.copytree(s, d, dirs_exist_ok=True)
        else:
            shutil.copy2(s, d)
    print("Backup completed!")

def send_email(subject, body, to_email, from_email, password):
    with smtplib.SMTP('smtp.gmail.com', 587) as smtp:
        smtp.starttls()
        smtp.login(from_email, password)
        msg = f'Subject: {subject}\n\n{body}'
        smtp.sendmail(from_email, to_email, msg)
    print("Email sent!")

if __name__ == "__main__":
    config = yaml.safe_load(open('config.yaml'))
    backup_folder(config['backup']['source'], config['backup']['destination'])
    send_email("Daily Task Done", "Backup completed successfully.", config['email']['to'], config['email']['from'], config['email']['password'])
