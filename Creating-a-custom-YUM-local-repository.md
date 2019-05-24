<pre># yum install createrepo</pre>

<pre># mkdir /media/cdrom</pre>

<pre># mount /dev/cdrom /media/cdrom</pre>

<pre># createrepo --database /media/cdrom</pre>

<code>
<pre># cat >> /etc/yum.repos.d/local.repo <<EOF
[customrepo]
name=Custom Repository
baseurl=file:///media/cdrom/
enabled=1
gpgcheck=0
EOF</pre>
</code>