<pre># sudo mysql -h localhost -u root -p</pre>

<pre>mysql> use mysql</pre>

<pre>mysql> update user set plugin='' where User='root';</pre>

<pre>mysql> flush privileges;</pre>