To access Nabla's servers you need to log in with ssh.

## Logging in with ssh
In this tutorial we assume that you want to access babel. If you want to access some other computer just exchange babel.nabla.no for the desired computer's name. We are also assuming that you already have a user on the cumputer you want to access. If this is not the case you need to obtain a user from someone that already has one.

This tutorial will be different depending upon which operating system you are using, so feel free to jump to the section that is relevant to your OS.

### Linux and Mac
For both Linux and Mac the process is quite simple since an ssh-client usually is preinstalled.
Open the terminal and write
`ssh username@babel.nabla.no`
then press enter.
Skip to the final section of this tutorial.

### Windows (PuTTY)
To log in with windows you need an ssh client. You can download PuTTY.
You can find the desired putty.exe for both 32 and 64 bit windows [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).
Run putty.exe and type 
`ssh username@babel.nabla.no`
in the HostName-box and then press open.
Skip to the final section of this tutorial.

### Final section
If this is the first time accessing babel from your current computer you need to trust the computer to access it.
Now you will normally be prompted with
`username@babel.nabla.no's password:`
Type your password and then enter. Now you should have access and your command line prompt should say
`username@babel:~$`
Note that the password is normally not displayed when typing.
