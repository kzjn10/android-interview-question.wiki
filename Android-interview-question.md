## Basic
1. Activity lifecycle

![Lifecycle](https://developer.android.com/guide/components/images/activity_lifecycle.png)

[Understand the Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)[Incorporate Lifecycle-Aware Components](https://developer.android.com/codelabs/android-lifecycles?index=..%2F..%2Findex#1)

2. Fragment lifecycle
[Lifecylce](https://developer.android.com/guide/fragments/lifecycle)


## Jetpack
1. LiveData (is an observable data holder class)
[>>>](https://developer.android.com/topic/libraries/architecture/livedata)

2. LiveData vs MutableLiveData vs MediatorLiveData
[>>>](https://medium.com/mobile-app-development-publication/understanding-live-data-made-simple-a820fcd7b4d0)

3. Navigation

4. SaveViewModel

5. Hilt


## Jetpack Compose


## Memories Leak


## Security


## Proguard


## Scrum
[>>>](https://scrumguides.org/scrum-guide.html)


## Libraries
1. Compare Dagger 2 vs Hilt
2. Compare Dagger 2, Hilt & Koin
3. Dagger 2 advantages 
- Loosely-coupled dependencies
- Easy for refactoring
- Easy for testing
- Reusable code
-----------

- Simplifies access to shared instances. Just as the ButterKnife library makes it easier to define references to Views, event handlers, and resources, Dagger 2 provides a simple way to obtain references to shared instances. For instance, once we declare in Dagger our singleton instances such as MyTwitterApiClient or SharedPreferences, we can declare fields with a simple @Inject annotation:

- Easy configuration of complex dependencies. There is an implicit order in which your objects are often created. Dagger 2 walks through the dependency graph and generates code that is both easy to understand and trace, while also saving you from writing a large amount of boilerplate code you would normally need to write by hand to obtain references and pass them to other objects as dependencies. It also helps simplify refactoring, since you can focus on what modules to build rather than focusing on the order in which they need to be created.

- Easier unit and integration testing Because the dependency graph is created for us, we can easily swap out modules that make network responses and mock out this behavior.

- Scoped instances Not only can you easily manage instances that can last the entire application lifecycle, you can also leverage Dagger 2 to define instances with shorter lifetimes (i.e. bound to a user session, activity lifecycle, etc.).

Disadvantages


[Dependency Injection with Dagger 2](https://guides.codepath.com/android/dependency-injection-with-dagger-2#advantages)

4. Recyclerview Pool
[RecyclerView optimization using RecycledViewPool](https://androidexplained.github.io/android/ui/2020/11/09/recycler-view-optimization-pool.html)
[VN-Doc](https://vntalking.com/thu-thuat-toi-uu-toc-do-recyclerview-long-nhau.html)

5. Recylerview vs Listview
[VN-Doc](https://viblo.asia/p/difference-between-listview-and-recyclerview-oOVlYqaol8W)

6. DiffUtils
[Speed up Your Android RecyclerView Using DiffUtil](https://www.raywenderlich.com/21954410-speed-up-your-android-recyclerview-using-diffutil)

## MVVM
[Understanding MVVM Architecture in Android](https://medium.com/swlh/understanding-mvvm-architecture-in-android-aa66f7e1a70b)


## Tech Stack
1. https://lanars.com/blog/best-tech-stack-for-mobile-app-developmen