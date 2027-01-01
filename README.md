
# CSC 4726 Final Project: Mini Office Server

- Name: Hasan Ali Rizvi
- Registration number: 2312322
- Section: C
- N: 322

## setup.sh
This script sets up my small office. It creates two groups sales322 and hr322, adds two users to each, and makes a folder for each team. Only the team can open its own folder, and only root can open the backup folder. I can run it again without breaking anything.

Run: `sudo ./setup.sh 322`

## backup.sh
This script makes a backup of a team's folder. It first checks that I gave a team name and that the folder exists. Then it compresses the folder into a .tar.gz file with today's date and saves it in /srv/backups.

Run: `sudo ./backup.sh sales322`

## Cron jobs

    30 2 * * * /home/hasan/csc4726-final-2312322/backup.sh sales322
    30 2 * * * /home/hasan/csc4726-final-2312322/backup.sh hr322

These back up both teams every night at 2:30 am, as long as the machine is running at that time.

## On a real office server
I would not keep the backups only on the same machine, because if its disk fails, both the files and the backups are lost. I would follow the 3-2-1 rule: three copies of the data, on two types of storage, with one kept somewhere else, such as cloud storage. I would also test restoring from time to time and delete very old backups so the disk does not fill up.
