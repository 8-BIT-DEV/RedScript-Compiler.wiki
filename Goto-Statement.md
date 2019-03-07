The Goto Statement Will Call A Function

Basic Syntax:
goto "Function"()

This Is For A Function With No Paramaters So No Input

More Syntax:
goto "Function"( int "4" string "Hello World" int "1")

Note:
You Can Not Modify Paramaters After There Set And You Set Them To 0 Or "" They Will No Be Changed Due To That Being The Default For Paramaters Upon There Creation

You Can Get This Error If You Input A String Instead Of A Int

Exception in thread "main" java.lang.NumberFormatException: For input string: "Hi There"
	at java.lang.NumberFormatException.forInputString(Unknown Source)
	at java.lang.Integer.parseInt(Unknown Source)
	at java.lang.Integer.parseInt(Unknown Source)
	at red.compiler.Compiler.Compile(Compiler.java:151)
	at red.compiler.Compiler.createCompile(Compiler.java:42)
	at red.compiler.Tokenizer.createToken(Tokenizer.java:215)
	at red.compiler.Tokenizer.<init>(Tokenizer.java:29)
	at red.compiler.RedScript.enterPath(RedScript.java:22)
	at red.compiler.RedScript.<init>(RedScript.java:8)
	at red.compiler.RedScript.main(RedScript.java:12)