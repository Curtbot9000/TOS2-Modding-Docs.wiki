### Q: I want to access a field/method in a BMG class, but it's private so the compiler doesn't let me. Is there a workaround?
A: Yes. You need to do two things. First, take your Assembly-CSharp.dll and pass it through an assembly publicizer of your choice. Then, make sure you enable "Allow unsafe code" in your build settings (otherwise it will compile, but throw errors when executing).


### Q: My game instantly crashes when loading something from a Assetbundle - even if it is the correct assetbundle for my platform - with a very cryptic stack trace that starts with "graphics device is [something]". How can I fix this?
A: This might be related to [this](https://issuetracker.unity3d.com/issues/loading-textmesh-pro-prefab-from-assetbundle-crashes-editor-when-buildassetbundleoptions-dot-disablewritetypetree-option-is-used) unity issue. The cause is textmeshpro components, so if you have them in the asset you are trying to load, the fix is to swap them for (legacy) text components.

