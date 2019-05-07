How to set up Essence on your machine:

0. Download and install the [Java Standard Development Kit (SDK)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)  
   1. Make a note of where you install this. You'll need that location later when adding an IntelliJ SDK.
0. Install [IntelliJ](https://www.jetbrains.com/idea/download/).
   1. For the install wizard just keep clicking **next**.
   1. Then check **Run IntelliJ IDEA** and click **finish** to open IntelliJ.   
        1. If you get a message about the path being inaccessible, exit out and reopen Intellij
   1. Set the UI Theme to be whatever you want (I prefer "Darcula")
   1. Leave all the default plugins.
   1. Don't install any featured plugins.
1. IntelliJ should be open with a main menu screen with a few options.
1. Click **Check out from Version Control** and click **GitHub** from the drop down menu.
   1. For **Auth Type** choose **Password** from the drop down menu.
   1. Leave host as **github.com**.
   1. Enter your **GitHub username** into the **Login text field**.
   1. Enter your **GitHub password** into the **Passowrd text field**.
   1. Leave **Save credentials** checked for ease of use later on.
   1. Click **Login**.
1. On the **Clone Repository** dialog that pops up...
   1. Select **`https://github.com/Marist-SDN-SecureCloud/Blockchain.git`** from the **Git Repository URL** dropdown.
   1. Leave **Parent Directory** and **Directory Name** as their defaults.
   1. Click **Clone**.
1. IntelliJ will ask you: `You have checked out an IntelliJ Project:` ... `Would you like to open it?`
   1. Click **Yes**.
1. IntelliJ will open the project for you and present you with a pretty blank page.
   1. Type **`Alt+1`** to open the file structure bar on the left.
   1. Expand the `Blockchain [Blockchain]` folder.
   1. Expand the `lib` folder. This is where all of Essences' dependencies are stored.
   1. Make sure all of the `.jar` files have drop down carets to the left of them. For each one that does not...
      1. Right click it and select **Add as Library** towards the bottom of the right click list.
      1. A `Create Library` dialog will appear. Simply click **OK**.

# Running Essence

0. Within the IntelliJ project view, navigate to `Blockchain/src/edu.marist.jointstudy.essence/api` and open **`CommandLine`**, the Java class that contains the entry point into the application.
1. IntelliJ will warn you that `Project SDK is not defined`. Click **`Setup SDK`** in the right of the warning.
   1. Click **Configure**.
   1. Click the green **+** button at the top left and select **JDK** from the drop down.
   1. Navigate to where you installed the JDK. This is probably in `C:/Program Files/Java/`. Make sure to click the **`jdkX.X.X_XXX`** and **NOT** the `jreX.X.X_XXX`.
   1. You should see a folder called `1.8` added to the left. Essence required Java version 1.8 and higher to run.
   1. Click **OK** and **OK**.
1. With the Project SDK installed, right click `CommandLine` and select **Run `CommandLine.main()`**. It will throw an exception about not enough arguments. This is okay.
1. In the top right, select the drop down box entitled **CommandLine** to the left of the green play button.
1. Select **Edit Configurations...**.
   1. In the **Configuration Tab** on the right portion of the dialog, enter **`8082`** into the text box for **Program Arguments**.
   1. Click **Apply** then **OK**.
1. Click the **green play button** in the top right to run the program with the edited configuration.
   1. A bunch of logging information about the server should appear.
1. Your server is now ready to receive requests on `127.0.0.1:8082`.

Check out [[Rest API Proposal]] for a list of available rest endpoints.

Check out [a collection of Postman requests](https://www.getpostman.com/collections/4bc756b50fac4eac4b6e) all curated to test your new server.

## Running Two Command Line Instances

This application is meant to be a peer on a network talking to other peers just like it. To simulate this, we need to run two instances of the same program at the same time, using different ports to talk to each other.

1. Let's create `Alice8082`, a peer running on port 8082, with port 8083 (Bob's port) as a friendly port.
   1. Click the drop down menu in the top right that's to the left of the green play button.
   1. Select **Edit Configurations...**.
   1. Click the green **+** button in the top left.
   1. In the drop down menu select **Application**.
   1. For **Name:** enter **Alice8082**.
   1. For **Main class:** enter **`edu.marist.joinstudy.essence.api.CommandLine`**.
   1. For **Program Arguments:** enter **`8082 8083`**. The second argument is a friendly port. We'll make Bob8083 next.
   1. Click **Apply** then **OK**.
1. Let's create `Bob8083`, another peer running on port 8083, with port 8082 (Alice's port) as a friendly port.
   1. Click the drop down menu in the top right that's to the left of the green play button.
   1. Select **Edit Configurations...**.
   1. Click the green **+** button in the top left.
   1. In the drop down menu select **Aplication**.
   1. For **Name:** enter **Bob8083**.
   1. For **Main class:** enter **`edu.marist.joinstudy.essence.api.CommandLine`**.
   1. For **Program Arguments:** enter **`8083 8082`**. The second argument is a friendly port (Alice's).
   1. Click **Apply** then **OK**.
1. Let's create `Alice8082 and Bob8083` so we can run both of them by clicking the green play button.
   1. Click the drop down menu in the top right that's to the left of the green play button.
   1. Select **Edit Configurations...**.
   1. Click the green **+** button in the top left.
   1. In the drop down menu click **Compound**.
   1. For **Name:** enter **`Alice8082 and Bob8083`**.
   1. Under **Name:** click the green **+** button and choose **`Alice8082`**.
   1. Click the same green **+** button and choose **`Bob8083`**.
   1. Click **Apply** then **OK**.
1. Click the green play button on the top right to launch both Alice and Bob.
1. You should have two tabs in the bottom pane of the screen, each with the name of the peer that's running (`Alice8082` and `Bob8083`)
1. You can monitor their logs in these tabs to verify that they are running.

## Running Two GUI Instances

Essence also comes with an Graphical User Interface (GUI) that controls the Peer. From it, you can:
* Create New Transactions
* View blocks in the Blockchain
* View the contents of transactions within a specific block
* View the sync status of this peer's version of the blockchain with other peers' versions.