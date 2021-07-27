This page describes a prioritized backlog of new vcpkg feature work and completion status. The backlog is prioritized based on feedback from existing vcpkg users and our goal to reach a larger C/C++ audience. 

### Feature Status
- [x] **Improved binary caching experience** 
  - [x] **Description:** vcpkg will allow you to cache library binaries to reduce installation times on other machines.
  - [x] **Specification/design document:** [Link to spec](https://github.com/microsoft/vcpkg/blob/master/docs/specifications/binarycaching.md)
  - [x] **Release date:** September 2020
- [x] **Versioning support** 
  - [x] **Description:** vcpkg will give you more flexibility by letting you specify the versions of libraries to install.
  - [x] **Specification/design document**: [Link to draft PR](https://github.com/microsoft/vcpkg/pull/11758)
  - [x] **Release date:** February 2021
- [x] **Manifest file support** 
  - [x] **Description:** vcpkg will support a manifest file that can specify all your dependencies declaratively and can be checked into source control.
  - [x] **Specification/design document:** [Link to spec](https://github.com/microsoft/vcpkg/blob/master/docs/specifications/manifests.md)
  - [x] **Release date:** September 2020
- [x] **Registries** 
  - [x] **Description:** vcpkg will allow you to easily install packages from multiple sources.
  - [x] **Specification/design document:** [Link to spec](https://github.com/microsoft/vcpkg/blob/master/docs/specifications/registries-2.md)
  - [x] **Release date:** February 2021 (Experimental initial release)
- [ ] **Ship vcpkg binary in Visual Studio**
  - [x] **Description:** vcpkg will be included by default with Visual Studio C++ workloads. 
  - [ ] **Release date:** TBD - Estimated Q2 2021
- [ ] **Ship vcpkg binary in Visual Studio Code C++ extension** 
  - [x] **Description:** vcpkg will be included by default with Visual Studio Code C++ extension. 
  - [ ] **Release date:** TBD - Estimated Q2 2021

### More Details

**Vcpkg will allow you to cache library binaries to reduce installation times on other machines.** Today, vcpkg downloads source code to your machine and builds it locally. This allows you to produce a binary that is validated against your build requirements and is compatible with your project. But there are instances where the same library, built the same way, is required on multiple machines. Some examples include a continuous integration setup with several build machines, or multiple developers collaborating on the same project from their local dev boxes. Going forward, vcpkg will allow you to do one local build then cache the produced binaries to a file share or binary hosting service of your choice (e.g. Azure Artifact Storage). The next time a “vcpkg install” command is run on another machine, vcpkg will be able to download the pre-build binary directly from the cache instead of running another build. This can save significant time, especially for larger projects with many build machines.


**Vcpkg will give you more flexibility by letting you specify the versions of libraries to install.** By default, vcpkg provides a catalog of over 1300 libraries that are all tested against each other for compatibility at a specific snapshot in time. This means you can pick and choose which dependencies you need without worrying about version conflicts, but it also takes away the flexibility of being able to lock yourself to older versions of specific libraries. We believe a good package manager should be flexible for advanced users, so we will enable a way for users to specify library versions during installs. If you understand your dependency graph and are willing to take on some of the responsibility for compatibility testing, you will be able to stay on older versions as long as you want. We will continue to run our own tests on the catalog, even at some different version levels for different libraries, but due to the extreme combinatoric possibilities here we will not have 100% coverage.


**Vcpkg will support a manifest file that can specify all your dependencies declaratively and can be checked into source control.** The idea is straightforward: you specify your dependencies, versions, and where they can be acquired from (in the case of private dependencies) in a file called vcpkg.json. That file can exist as part of your source code repo, and vcpkg can read the file to immediately acquire everything you need in a consistent way, every time.


**Vcpkg will allow you to easily install packages from multiple sources.** Also known as package federation. Today, vcpkg is primarily used to download a suite of popular open source libraries. We have over 1300 libraries available, but there are many private 1st party libraries used in enterprise environments and other smaller libraries that are not in our catalog. The goal with this feature is to make it easy to specify a place where libraries exist so you can download them with vcpkg. This way, vcpkg can manage ALL your dependencies, not just your open source ones. While teams will need to spend some time setting up this federated environment for their packages, in the long run it can save everyone time when they set up their development and continuous integration environments.


**Vcpkg will be shipped with Visual Studio and Visual Studio Code.** In Visual Studio, vcpkg will be included in all C++ workloads, while for Visual Studio Code, it will be shipped as part of the C++ extension. Both environments already have some support for vcpkg today, and we will continue improving on that integration going forward. The goal is to have a streamlined experience for acquiring your library dependencies when using these environments, and the first step is having the package manager already there so you can start using it right away.

