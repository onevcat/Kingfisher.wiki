> #### Everything has a beginning. For using a framework, it's installation.

## Versions

Kingfisher supports from Swift 4 from [version 5.0](https://github.com/onevcat/Kingfisher/releases/tag/5.0.0). If you are trying to use Kingfisher with an earlier Swift version, see the [release page](https://github.com/onevcat/Kingfisher/releases) to find what you need. We will use the latest version in this guide. But the installation process should be the same for all versions except the version number.

## Installation

> To install Kingfisher to a SwiftUI app, check the [SwiftUI Support](https://github.com/onevcat/Kingfisher/wiki/SwiftUI-Support) page instead.

### Swift Package Manager

### Caution

In Xcode 11.2, Swift Package Manager is broken when linking a generic type. Installing Kingfisher through SPM will trigger a runtime crash, so please choose other installation methods until Apple can give it a fix. See [#1330](https://github.com/onevcat/Kingfisher/issues/1330) for more.

~~From Xcode 11, you can use [Swift Package Manager](https://swift.org/package-manager/) to add Kingfisher to your project.~~

1. Select File > Swift Packages > Add Package Dependency. Enter `https://github.com/onevcat/Kingfisher.git` in the "Choose Package Repository" dialog.
2. In the next page, specify the version resolving rule as "Up to Next Major" with "5.8.0" as its earliest version.
3. After Xcode checking out the source and resolving the version, you can choose the "Kingfisher" library and add it to your app target.

![](https://user-images.githubusercontent.com/1019875/65651841-a3186f00-e04a-11e9-90df-22f379c5ccfa.png)

If you encounter any problem or have a question on adding package to an Xcode project, I suggest the [Adding Package Dependencies to Your App](https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app) guide article from Apple.

### CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

``` bash
$ gem install cocoapods
```

To integrate Kingfisher into your Xcode project using CocoaPods, specify it to a target in your `Podfile`:

``` ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.0'
use_frameworks!

target 'MyApp' do
  # your other pod
  # ...
  pod 'Kingfisher', '~> 5.0'
end
```

Then, run the following command:

``` bash
$ pod install
```

You should open the `{Project}.xcworkspace` instead of the `{Project}.xcodeproj` after you installed anything from CocoaPods.

For more information about how to use CocoaPods, I suggest [this tutorial](http://www.raywenderlich.com/64546/introduction-to-cocoapods-2).

### Carthage

[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager for Cocoa application. To install the carthage tool, you can use [Homebrew](http://brew.sh).

``` bash
$ brew update
$ brew install carthage
```

To integrate Kingfisher into your Xcode project using Carthage, specify it in your `Cartfile`:

``` ogdl
github "onevcat/Kingfisher" ~> 5.0
```

> To build Kingfisher 5.8.0 or later with Carthage, you need Xcode 11 or later. If you have to use Xcode 10 for a while, please use version 5.7.1 by changing `~> 5.0` to `== 5.7.1`.

Then, run the following command to build the Kingfisher framework:

``` bash
$ carthage update Kingfisher --platform iOS
# Or `--platform macOS`, `--platform tvOS`, `--platform watchOS`
```

At last, you need to set up your Xcode project manually to add the Kingfisher framework:

1. On your application targets’ “General” settings tab, in the “Linked Frameworks and Libraries” section, drag and drop each framework you want to use from the Carthage/Build folder on disk.

2. On your application targets’ “Build Phases” settings tab, click the “+” icon and choose “New Run Script Phase”. Create a Run Script with the following content:

  ``` 
  /usr/local/bin/carthage copy-frameworks
  ```

3. Add the paths to the frameworks you want to use under “Input Files”:

  ``` 
  $(SRCROOT)/Carthage/Build/iOS/Kingfisher.framework
  ```

4. Add the paths to the copied frameworks to the “Output Files”:

  ```
  $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/Kingfisher.framework
  ```

### Manually

It is not recommended to install the framework manually, but if you prefer not to use either of the aforementioned dependency managers, you can integrate Kingfisher into your project manually. A regular way to use Kingfisher in your project would be using the Embedded Framework.

- Add Kingfisher as a [submodule](http://git-scm.com/docs/git-submodule). In your favorite terminal, `cd` into your top-level project directory, and entering the following command:

``` bash
$ git submodule add https://github.com/onevcat/Kingfisher.git
```

- Open the `Kingfisher` folder, and drag `Kingfisher.xcodeproj` into the file navigator of your app project, under your app project.
- In Xcode, navigate to the target configuration window by clicking on the blue project icon, and selecting the application target under the "Targets" heading in the sidebar.
- In the tab bar at the top of that window, open the "Build Phases" panel.
- Expand the "Target Dependencies" group, and add `Kingfisher.framework`.
- Click on the `+` button at the top left of "Build Phases" panel and select "New Copy Files Phase". Rename this new phase to "Copy Frameworks", set the "Destination" to "Frameworks", and add `Kingfisher.framework` of the platform you need.

## Next

After installation, you could import Kingfisher to your project by adding this:

```swift
import Kingfisher
```

to the files in which you want to use Kingfisher.

Once you prepared, continue to have a look at the [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet) to see how to use Kingfisher.
