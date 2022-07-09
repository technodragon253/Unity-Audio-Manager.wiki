To begin using the system you simply need to download and unzip the repository into your project.

Next create an SfxContainer.

![](https://github.com/technodragon253/Unity-Audio-Manager/blob/master/Wiki%20Images/CreateSfxContainer.png)

Name it whatever you want (Boom, Enemy Death, etc.) This will be a container for a specific sound effect or set of similar sound effects.

Now add one or more clips to the SfxContainer.

![](https://github.com/technodragon253/Unity-Audio-Manager/blob/master/Wiki%20Images/AddNewItemToList.png) 

![](https://github.com/technodragon253/Unity-Audio-Manager/blob/master/Wiki%20Images/NewItemInList.png)

Select an audio clip from your project.

![](https://github.com/technodragon253/Unity-Audio-Manager/blob/master/Wiki%20Images/SelectAudioClip.png)

If you add multiple clips one will be picked at random any time you play the SfxContainer.


In order to call a sound from script you just need to put this one liner in your script.

`AudioManager.Instance().PlayOneShot(referenceToSfxContainer, SoundPosition);`

Replace "referenceToSfxContainer" with your... reference to an SfxContainer. And replace "SoundPosition" with a Vector3 that's the position the sound gets emitted from.

If you get stuck "Test.cs" has an example implementation.