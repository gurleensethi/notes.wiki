# Notes

## Description
A simple Android Notes Application developed using SQLite, RxJava, Fragments, SharedPreferences and MVP architecture. It allows users to create an account, delete account, login/logout, create notes, edit notes, delete notes.

## Application Architecture - MVP
The application uses the MVP architecture to layer the application in different parts and make it more modular. The project is `packaged by feature` which means the modules are developed independent of each other and entitle a single feature in the app on their own.

#### How the layers of MVP(Model-View-Presenter) are used : 

* ### Model
The model layer represents the data and application login. Its consists of the database, which is the primary source of storing and managing data(to get more details, check out the documentation on database).

* ### View
The view layer is responsible only for UI and displaying the data, it doesn't know from where the data is coming from. This helps is keeping the views simple and doesn't bloat it with unnecessary details. Fragments/Activities makeup the view layer.

* ### Presentation
The presentation layer serves as a connection between the model layer and the view layer. The view layer doesn't knows from where the data is coming, its only concern is the presenter providing it the data. The presenter is responsible for fetching the data from the model layer(database in our case) and send it to the view.

#### How is this design achieved in the app:
Every fragment/activity that needs to communicate with the data is divided into three files : View(Fragment/Activity itself), Presenter, Contract.

The view is the fragment/activity itself, the Presenter is a simple java class, the Contract is an interface which defines the functions that the view can call on the presenter and vice versa.

All the contracts derive from the BaseApp file which provides the generalised functions that every contract should have. Below are the interfaces in theBaseApp.

```
public interface BaseApp {
    interface View {
        Context getAppContext();
    }

    interface Presenter<T extends View> {
        void subscribe(T view);

        void unSubscribe();
    }
}
```

Each Presenter and View implement the Presenter and View interfaces defined for them respectively.

For Example, below is the Contract file for CreateNote feature in the app.

```
public interface CreateNoteContract {
    interface View extends BaseApp.View {
        void actionSuccessful();
    }

    interface Presenter extends BaseApp.Presenter<CreateNoteContract.View> {
        void saveNote(String title, String note);

        void updateNote(NoteModel noteModel);

        void deleteNote(NoteModel noteModel);
    }
}
```

You can see the View and Presenter extending the Base View and Base Presenter respectively as well as defining custom functions for more interactivity.

### Database design at a glance
The database sits in the model layer of the MVP architecture. It is developed in three files and is separated in its own module. It is designed in such a manner that you just copy the database module and use it in any app. It is not coupled with any other part of the application which gives it such a great portability. 

The database defines a set of API functions that the application can use to manipulate the database. The database utilises RxJava(more on that in next section) to create an asynchronous API, all the database processing is done on the IO thread, hence no database work is done on the MainThread of the Application which keeps the UI smooth without and jittering or lag. More details on the database can be found in the database documentation.

### Use of RxJava
The concept of reactive programming has been around from a while now. While it is tricky to understand at first, but once you understand it the power that it provides is designing scalable applications is priceless. 

RxJava is used in the database to open an API to the other application parts which they can utilise. In simple words here it how it works, most of the database function calls return an `RxObservable` which emit some kind of data to the Observer that is subscribing to this observable. All the functions schedule this observable to run on the `IO` thread and then return the result on the `MainThread`. A presenter calls any one of these functions and subscribes to the observable to get the data, once the code in the observable(which is the sqlite database code) is completed, it returns the result to the subscriber which is defined in the presenter and then the presenter takes the required action to send the data to the View.