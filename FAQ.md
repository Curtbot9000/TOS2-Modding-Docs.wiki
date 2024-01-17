### Q: I want to access a field/method in a BMG class, but it's private so the compiler doesn't let me. Is there a workaround?
A: Yes. You need to do two things. First, take your Assembly-CSharp.dll and pass it through an assembly publicizer of your choice. Then, make sure you enable "Allow unsafe code" in your build settings (otherwise it will compile, but throw errors when executing).

