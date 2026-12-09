# fedora-ublue-packages-repo
RPM repo to allow for easy updating of Universal Blue signed kernels, drivers, etc
```
sudo tee /etc/yum.repos.d/ublue-ghpages.repo << 'EOF'
[ublue-ghpages]
name=Universal Blue Signed Kmods (GitHub Pages)
baseurl=https://Tmonitor745.github.io/fedora-ublue-packages-repo/
enabled=1
gpgcheck=0
priority=1
EOF
```
