Before you run Hadoop program on a big cluster of computers, it is helpful to debug and test the Hadoop program locally. Here are the steps for Installing Hadoop on Mac OS X (10.8).

Before you install Hadoop on your Mac, you need make sure that:

1. You have Java and the latest JDK on your OS X system.
2. You have ssh on your OS X system.

## Step 1: Enable SSH to localhost
### Step 1.1: Remote Login
You need to enable Remote Login first. Open your **"System Preferences"**, then **"Sharing"**. Check **"Remote Login"** in **"Sharing"** panel.

### Step 1.2: SSH localhost
We will use the following two commands to enable ssh localhost without password:

`$:~ ssh-keygen -t rsa -P ""`

`$:~ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`

(Use the default path $HOME/.ssh/id_rsa.pub, directly click **enter** after the first command)

