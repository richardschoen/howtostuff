# Installing RUST on IBM i
The first round of RUST support was made available by IBM on 12/24/2026.  

The instructions listed below should get you started.   

## Create new repo file /QOpenSys/etc/yum/repos.d/ibmi-base-7.5.repo
Add the following contents to the repo file.
```
[ibmi-base-7.5]
name=IBM i base 7.5
baseurl=https://public.dhe.ibm.com/software/ibmi/products/pase/rpms/repo-base-7.5
enabled=1
gpgcheck=0
```

## Install RUST and related components
Run the following yum commands from a PASE or SSH terminal.   
```
yum install rust*
yum install cargo
yum install clippy
yum install clang21*
```
## Also install these two updates or Rust crates may not download
A crate is the smallest amount of code that the Rust compiler considers at a time. Crates can contain modules. Kind of like Rusts version of npm, maven, nugget, etc.
```
yum install ca-cert*
yum install openssl*
```
## Get the appropriate REQUIRED PTFs for libcxx1 to function properly
### For 7.6 the PTFs are 
```
5770-SS1 - SJ08143 
5770-999 - MJ12217
```

### For 7.5 the PTFs are 
```
5770-SS1 - SJ08142
5770-999 - MJ12216
This one not found for 5770-999 or 5770-SS1 - SJ09528. It didn't seem to be needed.    
```

## Create and run a hello_world app
Log into an SSH or other PASE terminal and type the following commands to generate and run your first sample RUST app.
```
cargo new hello_world
cd hello_world
cargo run
```
You should see: ```hello world``` if the program runs successfully.   

If the app runs as expected, you should be all set to get started working with RUST.
