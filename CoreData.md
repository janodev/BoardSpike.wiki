How to setup a manual stack

- Load the **managed object model** from the application bundle
- Create a **persistent store coordinator** with the model
- Ask the coordinator to load a **persistent store**
- Create one or more **managed object contexts**

How to setup a simplified stack

- Create a NSPersistentContainer

### Useful links

- [Core Data and Swift Package Manager](https://medium.com/@dmytro.anokhin/core-data-and-swift-package-manager-6ed9ff70921a) How to create a model with Swift only.
- Tutorials for NSPersistentContainer
  - [Adding Core Data to our project](https://www.hackingwithswift.com/read/38/3/adding-core-data-to-our-project-nspersistentcontainer)
  - [Building the Perfect Core Data Stack](https://cocoacasts.com/building-the-perfect-core-data-stack-with-nspersistentcontainer/)
  - [Easier Core Data Setup with Persistent Containers](https://useyourloaf.com/blog/easier-core-data-setup-with-persistent-containers/)
- Core Data by Tutorials. The last version (6th) doesn’t cover syncing Core Data with CloudKit, which is a feature of iOS 13.