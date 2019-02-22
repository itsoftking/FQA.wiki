
方法1
currentpath = createobject("Scripting.FileSystemObject").GetFolder(".").Path

方法2


currentpath = createobject("Scripting.FileSystemObject").GetFile(Wscript.ScriptFullName).ParentFolder.Path


