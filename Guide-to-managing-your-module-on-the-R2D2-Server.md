This document serves as a guide detailing how to gain access to the server, how to manage your module and a few more details.

## Requesting access
To access a container (a kind of virtual OS on which your module runs), you will need a username and password.
These credentials can be requested by sending a message via telegram or email to Florian Humblot (email: florian.humblot@student.hu.nl | telegram: @fhumblot), in this message you need to mention the module you're requesting access to as well as your e-mail address.

You'll receive a link in your e-mail address which will grant you access to the username and password of your module.

## Connecting to the Server
To connect to the server you have to be on the R2D2 network. This can be done by using an ethernet cable, which you can connect to the TP-Link router that is next to the server in the Lab. When you request the credentials to a module you'll also receive access to the wireless network.

## Logging in on the server

When you've established a connection with the R2D2 network, you can navigate to http://10.0.1.60:9000. 

![login-screen](https://user-images.githubusercontent.com/31630192/59848481-8f7fad00-9365-11e9-91ef-b33c8de266e2.png)

You'll be able to login to the management software using the account that was e-mailed to you.

## Navigating to your container

Once you're logged in, you'll see something like this:

![main_page](https://user-images.githubusercontent.com/31630192/59848632-ec7b6300-9365-11e9-8c18-d9fa3be92ea8.png)

Here you can click on the card highlighted in the next image:

![endpoint](https://user-images.githubusercontent.com/31630192/59848709-20568880-9366-11e9-984a-e939fff18065.png)

Once you've done that you'll go to the overview page of this "endpoint". Due to some restrictions in the RBAC (Role Base Access Control) system, we haven't been able to hide the options you shouldn't be fiddling with.
Please refrain from changing, adding or deleting *anything* in the tabs you can navigate to except for the 'container' tab. Should this happen anyways, please notify Florian Humblot or Nathan Hoekstra as soon as possible explaining what happened so we can remedy the issue with the least downtime feasible.

You should now click on the icon highlighted in red:

![container_card](https://user-images.githubusercontent.com/31630192/59848992-cefac900-9366-11e9-8f8d-46671699555b.png)

Afterwards you'll be greeted with the following screen:

![image](https://user-images.githubusercontent.com/31630192/59849036-ecc82e00-9366-11e9-8043-a22f2485062a.png)

This screen will show you the container(s) that is/are linked to your account.

**NOTE**: It's important that you do not create new containers without first consulting with the server team. We also ask you do not try to change anything in the tabs that are accessible from the sidebar.

## Container management

If you click on the name of your container, you'll be redirected to the following overview:

![container_details](https://user-images.githubusercontent.com/31630192/59849869-226e1680-9369-11e9-98e8-b49bc4f629ee.png)

There are mote options than are visible on this image, like "Access control", "Create image" and more.

Under normal circumstances, you will never have to use, change or remove anything that is categorized under the tabs "Access control", "Create image", "Container details" and "Connected networks".
These tabs have been configured by hand and should work out of the box. Modifying these can mean losing access to your container due to it becoming disconnected, crashing, or being removed. If you think you need to edit something under these tabs, please consult with the server team beforehand.

At the top of the page, you'll see a few quick actions.

|Button|Effect|Dangerous|
|---|---|---|
|Start|Starts the container|No|
|Stop|Stops the container|No*|
|Restart|Shuts the container down before starting it up again|No*|
|Pause|Freezes the conatiner state, you can resume whenever you want|No*|
|Resume|Starts a container in it's state as it was when it was paused.|No|
|Remove|__*Deletes the container PERMANENTLY*__|**YES**|
|Recreate|Deletes the container and rebuilds it from scratch. This will also fetch the latest version of the Python Build and your module from the release branch by default|No*|
|Duplicate/Edit|The same as the 'recreate' option but it allows for editing of certain options.|No*/Yes Please refrain from using this option.|

*except for the server_manager module, if this shuts-down, all other containers may crash

## Logs

The logs are where you'll find most useful information about your module's state. These can be accessed by clicking on the 'logs' button.

![log_highlighted](https://user-images.githubusercontent.com/31630192/59855041-6c102e80-9374-11e9-82a3-77d831f826a9.png)

You will not be able to edit the logs from here.

## Stats

The container management software can also show you information about the running processes and resource consumption of the container.

You can access the stat page by clicking on this link:
![stat_link](https://user-images.githubusercontent.com/31630192/59855154-b2fe2400-9374-11e9-94ca-ef9cec095799.png)

## Console

You can access your container through a console interface. This is currently only possible through the web-interface. 
To get access to the console, click on the following link:

![console_link](https://user-images.githubusercontent.com/31630192/59855609-931b3000-9375-11e9-89b6-fbe6bded8e1a.png)

Then, you'll need to select the correct console:
![console_selection](https://user-images.githubusercontent.com/31630192/59855713-c362ce80-9375-11e9-9bbe-cd0f974c807d.png)
__*It's important to select `/bin/sh` as your console as the other ones aren't installed!*__

Once you've selected the correct console you can click on the `connect` button.
You'll then be presented with a console, the commands you enter are forwarded and then executed on the container.

Should anything go wrong, if you delete something, or break something, just return to the container page and click on 'recreate'. You will lose all your modifications.
One of the things you can do through the console is test new code. To do this, you can go to the module folder and then run `git checkout feature-branch_I_want_to_test` to see your changes live.

By default, the console will open in the directory of your module, so you shouldn't have to change directories to run git commands on your module.

The directory for the python-build-path is by default: `/app/r2d2-python-build`.
The directory for your module by default is: `/app/r2d2-python-build/modules/$your_module_name`
The default branch for the python-build-environment is: `release`
The default branch for the modules is: `release`

If you wish to change the default branch of your module to something else, please send a message to Florian Humblot or make an issue on https://github.com/r2d2-2019/server/issues

When you're done, don't forget to click the 'disconnect' button above the console, this is to prevent the container from hanging on to the connection.
![console_screenshot](https://user-images.githubusercontent.com/31630192/59858115-a5e43380-937a-11e9-9703-8b8c2ec1bf56.png)

