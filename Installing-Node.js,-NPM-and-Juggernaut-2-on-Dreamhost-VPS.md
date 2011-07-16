    mkdir downloads
    cd downloads
    git clone https://github.com/joyent/node.git

Find the latest version

    git tag

This will list all of the tags in the repository. The latest stable build will be the highest even version number. As of writing this 0.4.9 is the latest. We need to check out that version.

    git checkout v0.4.9

Now we make a local bin, configure, compile and install node

    mkdir -p ~/local/bin
    ./configure --prefix=~/local
    make
    make install

We must then add the new bin to the path variable

    export PATH=$PATH:$HOME/local/bin
    echo "export PATH=$PATH:$HOME/local/bin" >> ~/.bashrc
    echo "export PATH=$PATH:$HOME/local/bin" >> ~/.bash_profile

Node should now work. This will give you the version of node that is installed and should match the version we checked out earlier.

    node --version

Next we need the node package manager npm. This will download and install it.

    curl http://npmjs.org/install.sh | sh

Lets check that it installed

    npm --version

Current NPM version is 1.0.17
