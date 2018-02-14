# AppContainer

The first thing we need to do to setup your DI container is creating a class responsible for that. Let's call it AppContainer.
To design it's API, let's think how we want your AppDelegate to look like, when resolving all the application dependencies.
If you have seen the [previous](https://github.com/viniciusaro/SwiftResolver/wiki) infrastructure we have build, you know that we need to start our application with a `GithubViewController`, that has two dependencies, `GithubRepository` and `AuthenticationRepository`. having that in mind, what we want to do is just `resolve` that type with one call to the container:

```swift
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        
        let window = UIWindow(frame: UIScreen.main.bounds)
        self.window = window
        
        let container = AppContainer()
        let viewController = container.resolve() as GithubViewController
        window.rootViewController = viewController
        window.makeKeyAndVisible()
        
        return true
    }
}
```

Now we can start designing our `AppContainer` class:

```swift
final class AppContainer {
    func resolve<T>() -> T {
        // resolve any instance of type T
    }
}
```

That's the only method we need to make available to the outside world. To implement it, all we need is to create a `Container` provided by `SwiftResolver`

```swift

import SwiftResolver

final class AppContainer {
    private let container: Container

    func resolve<T>() -> T {
        return self.container.resolve()
    }
}
```

And for that to work, we need to register all types that will be needed by the application.

```swift

import SwiftResolver

struct AppDependencies {
    // list any depedencies needed to register classes
}

final class AppContainer {
    private let container: Container

    init(dependencies: AppDependencies) {
        self.registerWith(dependencies: dependencies)
    }

    func resolve<T>() -> T {
        return self.container.resolve()
    }

    private func registerWith(dependencies: AppDependencies) {	
        self.container.register { RequestProvider() }

        self.container.register { GithubRepository(requestProvider: $0) }

        self.container.register { AuthenticationRepository(requestProvider: $0) }

        self.container.register { GithubViewController(githubRepository: $0, authRepository: $1) }
    }
}
```