The purpose of Projeny is to allow your Unity3D project to easily scale in size without heavily impacting development time.

Projeny allows you to:

* Share any Unity assets (code, scenes, prefabs, etc.) across multiple different Unity projects without copy and pasting
* Instantly switch between platforms
* Easily upgrade or downgrade installed asset store packages
* Optimize compile time of your project by getting Unity to only recompile the code that changes most often
* Split up your project into discrete packages, so that you can manage the dependencies between each, instead of having one giant Unity project of inter-related files
* Declare dependencies between packages, so that you always get the packages that you need without needing to hunt down missing libraries or broken links
* Generate a more intelligent Visual Studio solution than the Unity default, using package dependencies to create csproj dependencies

See below for details on how Projeny achieves all these features.

This project is open source.  If you're interested in helping, great!  There's still a number of features we'd like to support eventually (in particular we need help with supporting OSX).

NOTE: Projeny requires Unity3D 5.3.1 or higher, since it makes use of the `-buildTarget` command line switch is only fixed in 5.3.1

## Table Of Contents

* <a href="#installation">Installation</a>
* <a href="#overview">Overview</a>
* <a href="#advantages">Advantages of Using Projeny</a>
    1. <a href="#shared-files">Shared files between projects</a>
    2. <a href="#organization">Package Organization and Asset Store integration</a>
    3. <a href="#platform-switching">Near instant platform switching</a>
    4. <a href="#compilation-time-optimization">Compile time optimization</a>
    5. <a href="#platform-specific-folders">Platform specific package folders</a>
    6. <a href="#dependency-management">Dependency Management of Packages</a>
    7. <a href="#visual-studio-generation">More intelligent Visual Studio Solution generation</a>
* Usage Details
    * <a href="#managing-assetstore-assets">Managing Asset Store Assets / Releases</a>
    * <a href="#multiplepackagefolders">Using Multiple Package Folders</a>
    * <a href="#shareprojectsettings">Sharing Project Settings</a>
    * <a href="#directorylinksgotchas">Gotchas With Directory Links</a>
    * <a href="#faq">Frequently Asked Questions</a>
        * <a href="#workflow-create-package">How do I create a new package?</a>
        * <a href="#workflow-create-project">How do I create a new project?</a>
        * <a href="#workflow-create-new-config">How do I start an entirely new set of Projeny-based project from scratch?</a>
    * Configuration Files
        * <a href="#projeny-yaml">Projeny.yaml reference</a>
        * <a href="#project-yaml">ProjenyProject.yaml reference</a>
        * <a href="#package-yaml">ProjenyPackage.yaml reference</a>
    * <a href="#custom-release-registries">Custom Release Sources</a>
    * <a href="#command-line-reference">Command Line Reference</a>
* <a href="#appendix">Appendix</a>
    * <a href="#dllgotchas">A. "Gotchas" with using external assemblies:</a>
* <a href="#release-notes">Release Notes</a>
* <a href="#license">License</a>