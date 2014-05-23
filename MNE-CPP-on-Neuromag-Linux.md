## Qt 5

./configure -no-xcb -no-eglfs -no-directfb -no-linuxfb -no-kms -no-glib -no-gui -no-widgets -no-opengl -no-openssl -opensource -nomake examples -prefix /home/neuromag/RT_MNE_CPP/Qt/Qt5.3.0

Futex Error (RHEL 5.1 with gcc 4.1.2 compiler)

Replacing the this line in src/corelib/thread/qmutex_linux.cpp

``# include <linux/futex.h>``

with

``# define FUTEX_WAIT 0``

``# define FUTEX_WAKE 1``

## Firewall Configuration