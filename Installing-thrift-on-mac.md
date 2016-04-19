1.) check version: thrift -version
2.) Download thrift 0.8(or whatever version) from here.
3.) Unzip the above download and CD into it.
4.) Run: "./configure --disable-gen-cpp --with-cpp=no --disable-gen-c_glib --with-c_glib=no --disable-gen-perl --with-perl=no --disable-gen-python --with-python=no --disable-php --with-php=no --disable-gen-ruby --with-ruby=no"
5.) Run: "make"
6.) Run: "make install"
7.) Do: "/usr/local/bin/thrift -version" (Should be 0.8)
8.) Run: "sudo ln -s /usr/local/bin/thrift /opt/local/bin/thrift-0.8"
9.) "mvn clean install" should work now for Commons

** Check carefully if installation is completed successfully. If seeing error related to bison version so the following
1)brew install bison
2)brew link bison --force
