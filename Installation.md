`csMatrix` is available as a [NuGet package](https://www.nuget.org/packages/csMatrix/), and this is the recommended way to install it in your own projects. NuGet also makes it easier to keep it up-to-date, and integrates nicely with Visual Studio.

You can also download the source from GitHub and build it yourself if you prefer. This will get you the very latest version, even before its released on NuGet, and includes a whole bunch of xUnit tests too. However, it could possibly be a little unstable, and may even change before the next release. Use with caution.

## Visual Studio 2017, including Community Edition

### Windows
With your solution open, go to the **Tools > NuGet Package Manager** menu, and select either the
**Package Manager Console** or **Manage NuGet Packages for Solution...**. The second option is a 
little more user-friendly: you are provided with a UI which you can use to search for **csMatrix**.
Once found, select it, select the project(s) you want to add it to, then press **Install**.

The **Package Manager Console** option opens a new command line in Visual Studio. Paste the
following code to install csMatrix:

**`Install-Package csMatrix`**

### Mac OSX
Right-click your project and choose **Add > Add NuGet Packages**. Search for **csMatrix**,
select it, then click the 'Add Package' button.

## Command Line

Users working outside Visual Studio might prefer to use the .NET CLI to install. The command to
use is:

**`dotnet add package csMatrix`**