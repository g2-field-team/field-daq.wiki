1: Making a directory for mounting

   `sudo mkdir –p /cvmfs/gm2.opensciencegrid.org`
2: Following these instructions to install CVMFS

* Install EPEL

    `` sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm``
* Install the Yum priorities package

    `sudo yum install yum-plugin-priorities`
* Install OSG Repositories

     `sudo rpm –Uvh https://repo.grid.iu.edu/osg/3.3/osg-3.3-el6-release-latest.rpm`
* Install CVMFS

    `sudo yum install org-oasis`
* Configure Fuse: Create or edit /etc/fuse.conf. It should contain a line:

    `user_allow_other`
* Configure CVMFS: 

(1) Create or edit `/etc/cvmfs/default.local`. Its contents should be

     #Pull repositories that are in /cvmfs/*.* 
     CVMFS_REPOSITORIES="gm2.opensciencegrid.org"  
     # Talk directly to the stratum 1 server unless overriden in domain.d files 
     CVMFS_HTTP_PROXY=DIRECT 
     # Expand quota (units in MB) 
     CVMFS_QUOTA_LIMIT=20000 

(2) Backup existing file(s) in '''/etc/cvmfs/config.d''' and delete them
(3) Add gm2.opensciencegrid.org.conf to '''etc/cvmfs/config.d''', it should contain

    CVMFS_SERVER_URL="http://cvmfs-s1bnl.opensciencegrid.org:8000/cvmfs/@fqrn@;http://cvmfs-s1fnal.opensciencegrid.org:8000/cvmfs/@fqrn@;http://cvmfs-s1goc.opensciencegrid.org:8000/cvmfs/@fqrn@"

* Mount the CVMFS for gm2

    sudo mount -t cvmfs gm2.opensciencegrid.org /cvmfs/gm2.opensciencegrid.org
You can also make a script for this command for future use.

3: For more information, checkout

    https://cdcvs.fnal.gov/redmine/projects/g-2/wiki/CVMFS
    https://twiki.grid.iu.edu/bin/view/Documentation/Release3/InstallCvmfs

4: After mounting the gm2 CVMFS, the directory '''/cvmfs/gm2.opensciencegrid.org should contain '''

    README  log  prod  prod7