_This wiki provides an overview of how SwiftResolver should be used in your project, where to make the initial setup and how to do some more complex stuff, like configuring AB testing_

# Understanding with an example - Fetching from Github

In this first step, we'll try to build some infrastructre to make an API request from a view controller. This is usefull to understand why it is a good idea to have a container helping you manage your dependencies. 

# If you want to go straight to the container setup, go ahead to the [next page](https://github.com/viniciusaro/SwiftResolver/wiki/Project-Setup)

# Also you can have a look at a working example project in [here](https://github.com/viniciusaro/SwiftResolver/tree/master/tutorial/Example1)

## Basic Infrastructure

Let's suppose your first view controller fetches a list of github repositories and shows them on screen.
Your classes setup for doing that could be something like this:

The `RequestProvider` will be responsible for actually executing a request. It will touch the API directly and send a mapped model to it's caller.

```swift
final class RequestProvider {
    func get<Model: Decodable>(_ target: TargetType) -> Future<Model> {
    	// your implementation here
    }
}
```
The GithubRepository will use the `requestProvider` to make the requests and also will have some cached logic to make the API calls more efficient.
It will have the `requestProvider` injected via initializer.

```swift
final class GithubRepository {
    private let requestProvider: RequestProvider

    func repositories() -> Future<[GithubRepositoryInformation]> {
        // calls requestProvider and deals with cached data
    }
}
```

This is the model we will parse from the API response.
```swift 
struct GithubRepositoryInformation: Decodable {
    let name: String
}
```
And finally the place where the request calls will take place. In the viewController we'll have the `githubRepository` injected via initializer as well

```swift
final class GithubViewController: UIViewController {
    private let githubRepository: GithubRepository

    override func viewDidLoad() {
        super.viewDidLoad()
        self.loadData()
    }
    
    private func loadData() {
        self.githubRepository.repositories()
            .observeOn(MainScheduler.instance)
            .onNext { result in
                switch result {
                case .success(let repositories):
                    print("repos: \(repositories)")
                case .error(let error):
                    print(error.localizedDescription)
                }
        }
    }
}
```

## The AppDelegate

To build this stack of classes your `AppDelegate` would have to look something like this:

```swift
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        
        let window = UIWindow(frame: UIScreen.main.bounds)
        self.window = window
        
        let requestProvider = RequestProvider()
        let githubRepository = GithubRepository(requestProvider: requestProvider)
        let viewController = GithubViewController(githubRepository: githubRepository)
        window.rootViewController = viewController
        window.makeKeyAndVisible()
        
        return true
    }
}
```

Not so bad, right?

But now, suppose you also want to show a repository detail when tapping a cell. Also, when seeing the detail, you want to be able to star that Github repository when tapping a button.

Let's create a detail view controller:

```swift
final class GithubDetailViewController: UIViewController {
    private let githubRepository: GithubRepository
    private let authRepository: AuthenticationRepository

    @objc func starButtonTapped() {
        // use your GithubRepository instance to make an star request.
    }
}
```

To star a repository on Github, you need to be logged in. To handle that, the detail controller also uses another repository called `AuthenticationRepository`. It checks wheater or not the current user is authorized to do that. Now, to push our detail controller directly from your main controller (not that I like this idea), we need an instance of the authRepository:


```swift
final class GithubViewController: UIViewController {
    func onCellSelected() {
        let detailViewController = GithubDetailViewController(githubRepository: self.repository, authRepository: self.authRepository)
        self.navigationController?.pushViewController(detailViewController, animated: true)
    }
}
```

This means `GithubViewController` will also have an `AuthenticationRepository` as dependency and we need to update our `AppDelegate`:

```swift
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        
        let window = UIWindow(frame: UIScreen.main.bounds)
        self.window = window
        
        let requestProvider = RequestProvider()
        let githubRepository = GithubRepository(requestProvider: requestProvider)
        let authRepository = AuthenticationRepository(requestProvider: requestProvider)
        let viewController = GithubViewController(githubRepository: githubRepository, authRepository: authRepository)
        window.rootViewController = viewController
        window.makeKeyAndVisible()
        
        return true
    }
}
```

You see where that's going to, right? If you have a complex application, this dependencies can get very complicated. That's why it can be a good idea to use a DI container to help you manage those dependencies. You can see a recommended approach for that in the [next page](https://github.com/viniciusaro/SwiftResolver/wiki/Project-Setup)