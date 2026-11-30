curl -s "https://api.github.com/repos/Prathamashastryc/File-Storage/contents/sort?ref=main" | grep -o '"download_url": *"[^"]*"' | cut -d'"' -f4 | xargs -n1 curl -fLO

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b135ff1-d7df-4571-bbe6-59179c12605c" />
