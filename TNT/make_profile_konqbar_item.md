##### Today we will make a konqueror sidebar items to make our life a bit more easier

#### Profile item in KonqSideBar
![](img/img_overview.png)

````
! Helpful if you are using a separate place to store your additional profile
  data.
````

The "Map of things"

- Situation - SSD and a regular HDD to store volatile data
- Profile - is another partition
- Goal - being able to access my profile data within konqueror easier than just a remembering a path to it.

1. Go to '~/.kde/share/apps/konqsidebartng/'
2. in 'filemanagement/entries' create 'profile.desktop' with next contents

````
[Desktop Entry]
Type=Link
URL=file:$USERPROFILE
Icon=switchuser
Name=Profile Folder
Comment=This folder contains your personal files
Open=false
X-KDE-TreeModule=Directory
X-KDE-KonqSidebarModule=konqsidebar_tree
X-KDE-TreeModule-ShowHidden=true
````

````
! Here $USERPROFILE is a variable that is crated using '/etc/env.d/XXlocal'
  file and '.bashrc' or '.bash_profile' file.
  It is updated upon KDE load and stays that way entire user session,
  kind of what is needed
````
