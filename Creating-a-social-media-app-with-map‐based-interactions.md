# Creating a social media app with map‐based interactions
> Benedikt Scholz

> **DISCLAIMER:** The following code might differ slightly from the code in the project repo, since I have done some minor reworks!

**This app will have the following features:**
- Location-tagged photo uploads
- User accounts with follow/unfollow mechanics
- Conditional rewards (stickers)


To run this example you will need a MapBox key as well as a supabase project.

## Description
This is a prototype for a social media app that aims to gamify the exploration of cities, regions and countries by prompting the user to take pictures at them and upload those into albums. As a reward the location marker´s color gets changed to green and if a certain amount of locations is "uncovered" in an area, the user gets a custom image, called a _sticker_ as a reward, which is displayed in their profile. 

## Preparations

### Preparing the Database

<img width="2290" height="1148" alt="db-schema" src="https://github.com/user-attachments/assets/8de7f4b7-b1f0-476e-a050-edd2cb3105d5" />

For your application to work, you will need the following tables:

**Albums**

| Column       | Type                     | Constraints/Notes                     |
|--------------|--------------------------|---------------------------------------|
| id           | serial                   | PRIMARY KEY                           |
| user_id      | uuid                     | NOT NULL, FOREIGN KEY (profiles.id)   |
| name         | text                     | NOT NULL                              |
| description  | text                     | NULL                                  |
| city         | text                     | NULL                                  |
| region       | text                     | NULL                                  |
| country      | text                     | NULL                                  |
| created_at   | timestamp with time zone | DEFAULT now()                         |

_Constraints:_
UNIQUE (user_id, name)


**Locations**

| Column       | Type                     | Constraints/Notes                     |
|--------------|--------------------------|---------------------------------------|
| id           | serial                   | PRIMARY KEY                           |
| name         | text                     | NOT NULL                              |
| description  | text                     | NULL                                  |
| latitude     | double precision         | NOT NULL                              |
| longitude    | double precision         | NOT NULL                              |
| created_at   | timestamp with time zone | DEFAULT now()                         |
| city         | text                     | NULL                                  |
| region       | text                     | NULL                                  |
| country      | text                     | NULL                                  |


**Rewards**

| Column            | Type                     | Constraints/Notes                     |
|-------------------|--------------------------|---------------------------------------|
| id                | serial                   | PRIMARY KEY                           |
| name              | text                     | NOT NULL                              |
| description       | text                     | NULL                                  |
| required_locations| integer                  | NOT NULL                              |
| location_type     | text                     | NOT NULL                              |
| location_value    | text                     | NOT NULL                              |
| created_at        | timestamp with time zone | DEFAULT now()                         |
| sticker_id        | integer                  | FOREIGN KEY (stickers.id)             |


**Stickers**

| Column       | Type                     | Constraints/Notes                     |
|--------------|--------------------------|---------------------------------------|
| id           | serial                   | PRIMARY KEY                           |
| name         | text                     | NOT NULL                              |
| description  | text                     | NULL                                  |
| image_url    | text                     | NOT NULL                              |
| created_at   | timestamp with time zone | DEFAULT now()                         |


**User Photos**

| Column       | Type                     | Constraints/Notes                     |
|--------------|--------------------------|---------------------------------------|
| id           | serial                   | PRIMARY KEY                           |
| user_id      | uuid                     | NOT NULL, FOREIGN KEY (profiles.id)   |
| album_id     | integer                  | NOT NULL, FOREIGN KEY (albums.id)     |
| photo_url    | text                     | NOT NULL                              |
| latitude     | double precision         | NOT NULL                              |
| longitude    | double precision         | NOT NULL                              |
| created_at   | timestamp with time zone | DEFAULT now()                         |
| location_id  | integer                  | FOREIGN KEY (locations.id)            |


**User Stickers**

| Column       | Type                     | Constraints/Notes                     |
|--------------|--------------------------|---------------------------------------|
| id           | serial                   | PRIMARY KEY                           |
| user_id      | uuid                     | NOT NULL, FOREIGN KEY (profiles.id)   |
| sticker_id   | integer                  | NOT NULL, FOREIGN KEY (stickers.id)   |
| earned_at    | timestamp with time zone | DEFAULT now()                         |

_Constraints:_
UNIQUE (user_id, sticker_id)

**Profiles**

| Column              | Type                     | Constraints/Notes                     |
|---------------------|--------------------------|---------------------------------------|
| id                  | uuid                     | PRIMARY KEY, FOREIGN KEY (auth.users.id) ON DELETE CASCADE |
| username            | text                     | NULL                                  |
| avatar_url          | text                     | NULL                                  |
| created_at          | timestamp with time zone | DEFAULT now()                         |
| following           | uuid[]                   | NULL                                  |
| followers           | uuid[]                   | NULL                                  |
| album_ids           | uuid[]                   | NULL                                  |
| earned_stickers     | integer[]                | DEFAULT '{}'                          |
| available_rewards   | integer[]                | DEFAULT '{}'                          |

**Visited Locations**
 Column       | Type         | Constraints                     |
 |--------------|--------------|---------------------------------|
 | id           | serial       | PRIMARY KEY                    |
 | user_id      | uuid         | FOREIGN KEY (profiles.id)          |
 | location_id  | integer      | FOREIGN KEY (locations.id)      |
 | created_at   | timestamp    | DEFAULT NOW()                   |

### SQL Definition

_NOTE_: the **Profiles** table has a reference to auth.users.id which is used for user authentication and is created and managed by supabase, you will not need to create this table by yourself!

---

### Project Setup

For this example we will be testing our app using an android emulator, to do this, we simply install **Android Studio** and go to the _Device Manager_ where we can add a device by pressing on the plus button. After the installation is done, we press the green start button and our device should boot up.

Next we will do the setup for app development, I personally chose to use **Visual Studio Code**, so the following explanation will be specific to this editor, but the [Flutter Documentation](https://docs.flutter.dev/install) has examples for other IDEs.

1. Installing Flutter: \To install Flutter, simply go to extensions, type it in and click install on the first result, this will set up FLutter and the Dart programming language on your device.
2. Installing the SDK: \Next click CTRL+SHIFT+P _(on Apple devices CMD+SHIFT+P)_ to open the command palette, type in "Flutter" and click **Flutter: New Project**, this will instantiate a new project and prompt you to install the Flutter SDK if it does not exist on your device. You should get a notification once it is installed.
3. Creating a project: \Press CTRL+SHIFT+P again and select **Flutter: New Project**, then select _Empty Application_ from the prompts, select a folder and enter your application name. This should set up the project for you with a _lib_ folder in which you will write your code and that already contains a main.dart file.
4. Making it run: \Now all that is left to do is to test whether everything functions as it should, to do so open the terminal in your project and enter _flutter doctor --android-licenses_ then accept everything, next start your emulator and enter _flutter run_ in your terminal, this should give you a prompt where you can select your device. If everything worked as it should, you should now see the example application pop up on your emulator.


Furthermore we need to allow our project to access the camera and GPS data by adding the following to the **android/app/src/main/AndroidManifest.xml** file:

```xml
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.CAMERA" />
```

---

### Adding Dependencies
Next up we need to add the dependencies needed for our project, to do so we simply edit our _pubspec.yaml_ to go from this:

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.6
```

To this:

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.6 # Library for icons
  supabase_flutter: ^2.0.0 # Supabase for auth, storage, and database
  flutter_map: ^5.0.0 # For MapBox integration
  latlong2: ^0.9.0 # Required for flutter_map
  image_picker: ^1.0.4 # For uploading photos
  path_provider: ^2.1.1 # For handling file paths
  path: ^1.8.3 # Utilities for working with file paths
  flutter_bloc: ^8.1.3 # For state management (optional)
  equatable: ^2.0.5 # For state management (optional)
  intl: ^0.18.1 # For date/time formatting
  cached_network_image: ^3.3.0 # For efficient image loading
  flutter_dotenv: ^5.1.0 # For environment variables (e.g., Supabase/MapBox keys)
  geolocator: ^14.0.2 # Used to access the device GPS services
```

Additionally we add our asset paths to the end of the document:

```yaml
  assets:
    - .env # Here we keep our keys
    - assets/images/ # The location for our default assets
```

## Creating the Actual App

Before we finally start to implement actual features, we need to setup some basics, first of all we split our _main.dart_ into _main.dart_ and _app.dart_

**main.dart** - handles initialization:
```dart
import 'package:flutter/material.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';
import 'package:mapbox_photo_app/app.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await dotenv.load(fileName: ".env");

  await Supabase.initialize(
    url: dotenv.env['SUPABASE_URL'] ?? '',
    anonKey: dotenv.env['SUPABASE_ANON_KEY'] ?? '',
  );

  runApp(const MapBoxPhotoApp());
```

**app.dart** - core app widget:
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/bloc/auth_bloc.dart';
import 'package:mapbox_photo_app/features/map/bloc/map_bloc.dart';
import 'package:mapbox_photo_app/routes/routes.dart';

class MapBoxPhotoApp extends StatelessWidget {
  const MapBoxPhotoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MultiBlocProvider( // Initialize blocs -> See Blocs section in the Explanations chapter
      providers: [
        BlocProvider(
          create: (context) => AuthBloc()..add(AuthCheckRequested()),
        ),
        BlocProvider(
          create: (context) => MapBloc(),
        ),
      ],
      child: MaterialApp( // Initialize app widget
        title: 'MapBox Photo App',
        debugShowCheckedModeBanner: false,
        theme: ThemeData(
          primarySwatch: Colors.blue,
          bottomNavigationBarTheme: const BottomNavigationBarThemeData(
            backgroundColor: Colors.white,
            selectedItemColor: Colors.blue,
            unselectedItemColor: Colors.grey,
          ),
        ),
        onGenerateRoute: AppRoutes.generateRoute, // Initaialize routing
        initialRoute: supabase.auth.currentSession != null ? '/main' : '/login',
      ),
    );
  }
}
```

**routes.dart** - Used to link different views
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/widgets/main_wrapper.dart';
import 'package:mapbox_photo_app/features/auth/screens/login_screen.dart';
import 'package:mapbox_photo_app/features/auth/screens/signup_screen.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';

class AppRoutes {
  static Route<dynamic> generateRoute(RouteSettings settings) {
    switch (settings.name) {
      case '/':
      case '/login':
        return MaterialPageRoute(builder: (_) => const LoginScreen());
      case '/signup':
        return MaterialPageRoute(builder: (_) => const SignupScreen());
      case '/main':
        return MaterialPageRoute(
          builder: (_) => const MainWrapper(initialIndex: 0),
        );
      case '/map':
        return MaterialPageRoute(
          builder: (_) => const MainWrapper(initialIndex: 0),
        );
      case '/albums':
        return MaterialPageRoute(
          builder: (_) => const MainWrapper(initialIndex: 1),
        );
      case '/profile':
        return MaterialPageRoute(
          builder: (_) => const MainWrapper(initialIndex: 2),
        );
      case '/search':
        return MaterialPageRoute(
          builder: (_) => const MainWrapper(initialIndex: 3),
        );
      default:
        return MaterialPageRoute(
          builder: (_) => Scaffold(
            body: Center(
              child: Text('No route defined for ${settings.name}'),
            ),
          ),
        );
    }
  }
}
```

As you can see, both the default route (_/_) and _/login_ lead to the login screen, just as _/main_ and _/map_ lead to the same view because we want the map to be the default displayed screen for our users, because this is where the main action happens. Further, you might have wondered why the routes, that have nothing to do with user authentification all lead to _MainWrapper(initialIndex: X)_, this is because we want the same navbar in all our views.

**main_wrapper.dart**
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:mapbox_photo_app/features/auth/bloc/auth_bloc.dart';
import 'package:mapbox_photo_app/features/map/screens/map_screen.dart';
import 'package:mapbox_photo_app/features/album/screens/album_screen.dart';
import 'package:mapbox_photo_app/features/profile/screens/profile_screen.dart';
import 'package:mapbox_photo_app/features/profile/screens/search_user_screen.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';
import 'package:mapbox_photo_app/features/auth/screens/login_screen.dart';

// Main wrapper for the app's bottom navigation and page routing.
class MainWrapper extends StatefulWidget {
  final int initialIndex; // Index of the initial tab to show

  const MainWrapper({super.key, this.initialIndex = 0});

  @override
  State<MainWrapper> createState() => _MainWrapperState();
}

class _MainWrapperState extends State<MainWrapper> {
  late int _currentIndex; // Tracks the currently selected tab
  late PageController _pageController; // Used to navigate PageViews
  bool _isInitialized = false;

  @override
  void initState() {  // Set the initial index and initialize the PageController
    super.initState();
    _currentIndex = widget.initialIndex;
    _pageController = PageController(initialPage: _currentIndex);
    _isInitialized = true;
  }


  // Updates the PageView if the initial index changes
  @override
  void didUpdateWidget(MainWrapper oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.initialIndex != oldWidget.initialIndex && _isInitialized) {
      _pageController.jumpToPage(widget.initialIndex);
    }
  }

  // Used to clean up the controller
  @override
  void dispose() {
    _pageController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return BlocListener<AuthBloc, AuthState>(
      // Redirects the user to the login page if they are not authenticated
      listener: (context, state) {
        if (state is AuthUnauthenticated) {
          Navigator.of(context).pushNamedAndRemoveUntil(
            '/login',
            (Route<dynamic> route) => false,
          );
        }
      },
      child: Scaffold(
        resizeToAvoidBottomInset: false,
        body: PageView(
          controller: _pageController, // Adds the PageController to PageView
          onPageChanged: (index) {
            setState(() {
              _currentIndex = index;
            });
          },
          children: [ // Adds the main pages
            const MapScreen(),
            const AlbumScreen(),
            _buildProfileScreen(context),
            const SearchUsersScreen(),
          ],
        ),
        bottomNavigationBar: BottomNavigationBar(
          currentIndex: _currentIndex,
          onTap: (index) {
            _pageController.jumpToPage(index); 
          },
          type: BottomNavigationBarType.fixed,
          selectedItemColor: Colors.blue,
          unselectedItemColor: Colors.grey,
          showSelectedLabels: true,
          showUnselectedLabels: true,
          items: const [
            BottomNavigationBarItem(
              icon: Icon(Icons.map),
              label: 'Map',
            ),
            BottomNavigationBarItem(
              icon: Icon(Icons.photo_album),
              label: 'Albums',
            ),
            BottomNavigationBarItem(
              icon: Icon(Icons.person),
              label: 'Profile',
            ),
            BottomNavigationBarItem(
              icon: Icon(Icons.search),
              label: 'Search',
            ),
          ],
        ),
      ),
    );
  }

  // Builds the profile screen based on the authentication state.
  Widget _buildProfileScreen(BuildContext context) {
    final authState = context.watch<AuthBloc>().state;
    if (authState is AuthAuthenticated) {
      return ProfileScreen(user: authState.user); // Show profile if logged in
    } else {
      return const LoginScreen(); // Show login screen if not logged in
    }
  }
}

```

**base_state.dart** - Tracks whether a widget is disposed to avoid errors
```dart
import 'package:flutter/material.dart';

abstract class BaseState<T extends StatefulWidget> extends State<T> {
  bool _isDisposed = false;

  @override
  void dispose() {
    _isDisposed = true;
    super.dispose();
  }

  bool get isDisposed => _isDisposed;

  bool get isMounted => !_isDisposed && mounted;

  void safeSetState(VoidCallback fn) {
    if (isMounted) {
      setState(fn);
    }
  }
}
```

### Authentication Services

**user_model.dart** - The basis of our authentication system is the _UserModel_ which maps our **Supabase** model to something that we can use in our project:
```dart
import 'package:equatable/equatable.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

class UserModel extends Equatable {
  final String id;
  final String email;
  final String? username;
  final String? avatarUrl;
  final DateTime createdAt;
  final List<String> following;
  final List<String> followers;
  final List<String> albumIds;

  const UserModel({
    required this.id,
    required this.email,
    this.username,
    this.avatarUrl,
    required this.createdAt,
    this.following = const [],
    this.followers = const [],
    this.albumIds = const [],
  });

  factory UserModel.fromSupabaseUser(User supabaseUser, {Map<String, dynamic>? additionalData}) {
    return UserModel(
      id: supabaseUser.id,
      email: supabaseUser.email ?? '',
      username: additionalData?['username'],
      avatarUrl: additionalData?['avatar_url'],
      createdAt: DateTime.parse(supabaseUser.createdAt.toString()),
      following: List<String>.from(additionalData?['following'] ?? []),
      followers: List<String>.from(additionalData?['followers'] ?? []),
      albumIds: List<String>.from(additionalData?['album_ids'] ?? []),
    );
  }

  @override
  List<Object?> get props => [
        id,
        email,
        username,
        avatarUrl,
        createdAt,
        following,
        followers,
        albumIds,
      ];
}
```

**auth_repository.dart** - Handles the main databae interacontains and also some methods that will be important later, as you can see, we utilize the integrated authentication services provided by **Supabase**
```dart
import 'package:supabase_flutter/supabase_flutter.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';

class AuthRepository {
  final SupabaseClient _supabaseClient = supabase;

  Future<UserModel?> signInWithEmail(String email, String password) async {
    final response = await _supabaseClient.auth.signInWithPassword(
      email: email,
      password: password,
    );
    if (response.user != null) {
      return await _fetchUserModel(response.user!);
    }
    return null;
  }

  Future<UserModel?> signUpWithEmail(String email, String password, String username) async {
    final response = await _supabaseClient.auth.signUp(
      email: email,
      password: password,
    );
    if (response.user != null) {
      await _supabaseClient.from('profiles').insert({
        'id': response.user!.id,
        'username': username,
        'avatar_url': null,
        'following': [],
        'followers': [],
        'album_ids': [],
      });
      return await _fetchUserModel(response.user!);
    }
    return null;
  }

  Future<void> signOut() async {
    await _supabaseClient.auth.signOut();
  }

  Future<UserModel?> getCurrentUser() async {
    final supabaseUser = _supabaseClient.auth.currentUser;
    if (supabaseUser != null) {
      return await _fetchUserModel(supabaseUser);
    }
    return null;
  }

  // Return a Usermodel with our supabase.auth user as well as custom user profile data
  Future<UserModel> _fetchUserModel(User supabaseUser) async {
    final userData = await _supabaseClient
        .from('profiles')
        .select()
        .eq('id', supabaseUser.id)
        .single();
    return UserModel.fromSupabaseUser(supabaseUser, additionalData: userData);
  }

  // Other methods we will implement later

}
```

**auth_bloc.dart** - To handle the user interactions with our login and authentication system we use a [Bloc](#blocs) architecture:
```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:equatable/equatable.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/repositories/auth_repository.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';

part 'auth_event.dart';
part 'auth_state.dart';

class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final AuthRepository _authRepository;

  AuthBloc({AuthRepository? authRepository})
      : _authRepository = authRepository ?? AuthRepository(),
        super(AuthInitial()) {
    on<AuthLoginRequested>(_onLoginRequested);
    on<AuthSignupRequested>(_onSignupRequested);
    on<AuthLogoutRequested>(_onLogoutRequested);
    on<AuthCheckRequested>(_onCheckAuth);
  }

  Future<void> _onLoginRequested(
    AuthLoginRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    try {
      final user = await _authRepository.signInWithEmail(
        event.email,
        event.password,
      );
      if (user != null) {
        emit(AuthAuthenticated(user));
      } else {
        emit(const AuthError("Login failed. Please check your credentials."));
      }
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }

  Future<void> _onSignupRequested(
    AuthSignupRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    try {
      final user = await _authRepository.signUpWithEmail(
        event.email,
        event.password,
        event.username,
      );
      if (user != null) {
        emit(AuthAuthenticated(user));
      } else {
        emit(const AuthError("Signup failed. Please try again."));
      }
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }

  Future<void> _onLogoutRequested(
    AuthLogoutRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    try {
      await _authRepository.signOut();
      emit(AuthUnauthenticated());
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }

  Future<void> _onCheckAuth(
    AuthCheckRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    try {
      final user = await _authRepository.getCurrentUser();
      if (user != null) {
        emit(AuthAuthenticated(user));
      } else {
        emit(AuthUnauthenticated());
      }
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }
}
```

**auth_state.dart** - Defines all possible user authentication states
```dart
part of 'auth_bloc.dart';

abstract class AuthState extends Equatable {
  const AuthState();

  @override
  List<Object> get props => [];
}

class AuthInitial extends AuthState {}

class AuthAuthenticated extends AuthState {
  final dynamic user;

  const AuthAuthenticated(this.user);

  @override
  List<Object> get props => [user];
}

class AuthUnauthenticated extends AuthState {}

class AuthLoading extends AuthState {}

class AuthError extends AuthState {
  final String message;

  const AuthError(this.message);

  @override
  List<Object> get props => [message];
}
```

**auth_event.dart** - Contains equatable definitions for all possible actions that can influence the authentication to avoid unnecessary rebuilds
```dart
part of 'auth_bloc.dart';

abstract class AuthEvent extends Equatable {
  const AuthEvent();

  @override
  List<Object> get props => [];
}

class AuthLoginRequested extends AuthEvent {
  final String email;
  final String password;

  const AuthLoginRequested(this.email, this.password);

  @override
  List<Object> get props => [email, password];
}

class AuthSignupRequested extends AuthEvent {
  final String email;
  final String password;
  final String username;

  const AuthSignupRequested(this.email, this.password, this.username);

  @override
  List<Object> get props => [email, password, username];
}

class AuthLogoutRequested extends AuthEvent {}

class AuthCheckRequested extends AuthEvent {}
```

<img width="382" height="853" alt="login" src="https://github.com/user-attachments/assets/f1f62106-9d71-4253-8f64-70e388d539a0" />

**login_screen.dart** - This is the first screen that greets new users
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:mapbox_photo_app/features/auth/bloc/auth_bloc.dart';

class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Login')),
      body: BlocListener<AuthBloc, AuthState>(
        listener: (context, state) { // Send user to the actual app if they logged in successfully
          if (state is AuthAuthenticated) {
            Navigator.pushReplacementNamed(context, '/map');
          } else if (state is AuthError) {
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text(state.message)),
            );
          }
        },
        child: BlocBuilder<AuthBloc, AuthState>(
          builder: (context, state) {
            if (state is AuthLoading) {
              return const Center(child: CircularProgressIndicator());
            }
            return Padding(
              padding: const EdgeInsets.all(16.0),
              child: Form(
                key: _formKey,
                child: Column(
                  children: [
                    TextFormField(
                      controller: _emailController,
                      decoration: const InputDecoration(labelText: 'Email'),
                      keyboardType: TextInputType.emailAddress,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your email';
                        }
                        return null;
                      },
                    ),
                    TextFormField(
                      controller: _passwordController,
                      decoration: const InputDecoration(labelText: 'Password'),
                      obscureText: true,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your password';
                        }
                        return null;
                      },
                    ),
                    const SizedBox(height: 20),
                    ElevatedButton( // Login Buttton
                      onPressed: () {
                        if (_formKey.currentState!.validate()) {
                          context.read<AuthBloc>().add(
                                AuthLoginRequested(
                                  _emailController.text.trim(),
                                  _passwordController.text.trim(),
                                ),
                              );
                        }
                      },
                      child: const Text('Login'),
                    ),
                    TextButton( // Registration button
                      onPressed: () {
                        Navigator.pushNamed(context, '/signup');
                      },
                      child: const Text('Create an account'),
                    ),
                  ],
                ),
              ),
            );
          },
        ),
      ),
    );
  }
}
```

<img width="379" height="854" alt="signup" src="https://github.com/user-attachments/assets/5bae011e-484c-4466-ac26-21f6eff1c7e2" />

**signup_screen.dart** - This screen handles the creation of new user profiles
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:mapbox_photo_app/features/auth/bloc/auth_bloc.dart';

class SignupScreen extends StatefulWidget {
  const SignupScreen({super.key});

  @override
  State<SignupScreen> createState() => _SignupScreenState();
}

class _SignupScreenState extends State<SignupScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _usernameController = TextEditingController();

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    _usernameController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Signup')),
      body: BlocListener<AuthBloc, AuthState>(
        listener: (context, state) { // Send user to map view after successful authentication
          if (state is AuthAuthenticated) {
            Navigator.pushReplacementNamed(context, '/map');
          } else if (state is AuthError) {
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text(state.message)),
            );
          }
        },
        child: BlocBuilder<AuthBloc, AuthState>(
          builder: (context, state) {
            if (state is AuthLoading) {
              return const Center(child: CircularProgressIndicator());
            }
            return Padding(
              padding: const EdgeInsets.all(16.0),
              child: Form(
                key: _formKey,
                child: Column(
                  children: [
                    TextFormField(
                      controller: _emailController,
                      decoration: const InputDecoration(labelText: 'Email'),
                      keyboardType: TextInputType.emailAddress,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your email';
                        }
                        return null;
                      },
                    ),
                    TextFormField(
                      controller: _passwordController,
                      decoration: const InputDecoration(labelText: 'Password'),
                      obscureText: true,
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter your password';
                        }
                        return null;
                      },
                    ),
                    TextFormField(
                      controller: _usernameController,
                      decoration: const InputDecoration(labelText: 'Username'),
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter a username';
                        }
                        return null;
                      },
                    ),
                    const SizedBox(height: 20),
                    ElevatedButton(
                      onPressed: () {
                        if (_formKey.currentState!.validate()) {
                          context.read<AuthBloc>().add(
                                AuthSignupRequested(
                                  _emailController.text.trim(),
                                  _passwordController.text.trim(),
                                  _usernameController.text.trim(), 
                                ),
                              );
                        }
                      },
                      child: const Text('Signup'),
                    ),
                    TextButton(
                      onPressed: () {
                        Navigator.pop(context);
                      },
                      child: const Text('Back to login'),
                    ),
                  ],
                ),
              ),
            );
          },
        ),
      ),
    );
  }
}
```

### Maps and Albums

For the map implementation we also use a _bloc pattern_ which is very similar to the one described above, thus I will not repeat my description here and start directly with an explanation of how we handle our location related logic. Our user should get the option to take a picture once they are close to a _point of interest_ which we can define in **supabase** using simple SQL queries like this, which has its pendant in the **location_model.dart** implementation:

```SQL
INSERT INTO public.locations (
  name,
  description,
  latitude,
  longitude,
  city,
  region,
  country
)
VALUES (
  'St. Stephen''s Cathedral',
  'Iconic Gothic cathedral in the heart of Vienna, known for its colorful tiled roof and towering spire. A popular spot for tourists and photographers.',
  48.2084,
  16.3731,
  'Vienna',
  'Vienna',
  'Austria'
);
```

**location_repository.dart** - Used to fetch the locations when needed
```dart
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/map/models/location_model.dart';

class LocationRepository {
  Future<List<Location>> fetchLocations() async {
    final response = await supabase.from('locations').select();
    return response.map((location) => Location.fromMap(location)).toList();
  }
}
```

<div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
  <div style="text-align: center; margin-right: 20px;">
    <img width="379" height="851" alt="unexplored_map" src="https://github.com/user-attachments/assets/09a66b86-6bfa-4dbc-988c-e5390a6bef5d" />
    <p><strong>Unexplored Area</strong><br>Map before user exploration</p>
  </div>
  <div style="text-align: center;">
    <img width="366" height="799" alt="Explored Map" src="https://github.com/user-attachments/assets/1f957e12-934e-4e12-b732-d7b1b17cf2af" />
    <p><strong>Explored Area</strong><br>Map after user exploration and photo uploads</p>
  </div>
  <div style="text-align: center;">
    <img width="383" height="795" alt="pampa_map" src="https://github.com/user-attachments/assets/10d4d6a3-afc1-4ba7-bf25-5a584d86e0ba" />
    <p><strong>Area without POIs</strong><br>Map with a location without POIs, note that the camera is not accessible here</p>
  </div>
</div>

**map_screen.dart** - Handles the overall map view, loads markers and handles the camera logic
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_map/flutter_map.dart';
import 'package:latlong2/latlong.dart';
import 'package:mapbox_photo_app/features/map/logic/map_logic.dart';
import 'package:mapbox_photo_app/features/map/logic/map_widget.dart';
import 'package:mapbox_photo_app/features/map/models/location_model.dart';
import 'package:supabase_flutter/supabase_flutter.dart';
import 'package:mapbox_photo_app/features/map/bloc/map_bloc.dart';

class MapScreen extends StatefulWidget {
  const MapScreen({super.key});

  @override
  State<MapScreen> createState() => _MapScreenState();
}

class _MapScreenState extends State<MapScreen> {
  final _supabaseClient = Supabase.instance.client;
  late final MapController _mapController;
  LatLng? _currentLatLng; // LatLng holds Latitude and Langitude
  List<Location> _locations = [];
  bool _isNearLocation = false;
  Location? _selectedLocation;
  Set<int> _locationsWithPhotos = {};
  bool _disposed = false;
  late MapLogic _mapLogic;

  @override
  void initState() {
    super.initState();
    _mapController = MapController();
    _mapLogic = MapLogic(_supabaseClient);
    WidgetsBinding.instance.addPostFrameCallback((_) { // Make sure that the map is loaded before getting our locations
      if (mounted) {
        context.read<MapBloc>().add(FetchCurrentLocation());
        context.read<MapBloc>().add(LoadLocations());
        _loadUserLocations();
      }
    });
  }

  @override
  void dispose() {
    _disposed = true;
    _mapController.dispose();
    super.dispose();
  }

  Future<void> _loadUserLocations() async { // Make sure that visited locations are marked correctly
    if (_disposed) return;
    try {
      final userId = _supabaseClient.auth.currentUser!.id;
      final response = await _supabaseClient
          .from('visited_locations')
          .select('location_id')
          .eq('user_id', userId);
      if (mounted) {
        setState(() {
          _locationsWithPhotos = response.map<int>((photo) => photo['location_id'] as int).toSet();
        });
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading locations: $e')),
        );
      }
    }
  }

  void _checkProximity() { // Check whether a picture can be taken
    if (_currentLatLng == null || _disposed) return;
    const double proximityRadius = 0.1;
    bool isNearLocation = false;
    for (final location in _locations) {
      final distance = _mapLogic.calculateDistance(_currentLatLng!, LatLng(location.latitude, location.longitude));
      if (distance <= proximityRadius) {
        isNearLocation = true;
        _selectedLocation = location;
        break;
      }
    }
    if (mounted) {
      setState(() {
        _isNearLocation = isNearLocation;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return BlocListener<MapBloc, MapState>(
      listener: (context, state) {
        if (state is UserLocationFetched && mounted) {
          setState(() {
            _currentLatLng = state.latLng;
            _checkProximity();
          });
          _mapController.move(state.latLng, 15.0);
        } else if (state is MapLoaded && mounted) {
          setState(() {
            _locations = state.locations;
            _checkProximity();
          });
        }
      },
      child: BlocBuilder<MapBloc, MapState>(
        builder: (context, state) {
          return MapWidget(
            mapController: _mapController,
            currentLatLng: _currentLatLng,
            locations: _locations,
            locationsWithPhotos: _locationsWithPhotos,
            onLocationButtonPressed: () {
              if (mounted) {
                context.read<MapBloc>().add(FetchCurrentLocation());
              }
            },
            onCameraButtonPressed: _addImage,
            isNearLocation: _isNearLocation,
          );
        },
      ),
    );
  }

  Future<void> _addImage() async {
    if (_selectedLocation == null || _disposed) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('No nearby location selected.')),
        );
      }
      return;
    }
    await _mapLogic.uploadPhoto(
      currentLatLng: _currentLatLng!,
      selectedLocation: _selectedLocation!,
      context: context,
      onPhotoUploaded: (locationId) {
        setState(() {
          _locationsWithPhotos.add(locationId);
        });
        _mapLogic.checkAndGrantStickers(_supabaseClient.auth.currentUser!.id, context);
      },
    );
  }
}

```

**map_widget.dart** - Loads the map itself and draws the markers
```dart
import 'package:flutter/material.dart';
import 'package:flutter_map/flutter_map.dart';
import 'package:latlong2/latlong.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';
import 'package:mapbox_photo_app/features/map/models/location_model.dart';

class MapWidget extends StatelessWidget {
  final MapController mapController;
  final LatLng? currentLatLng;
  final List<Location> locations;
  final Set<int> locationsWithPhotos;
  final Function() onLocationButtonPressed;
  final Function() onCameraButtonPressed;
  final bool isNearLocation;

  const MapWidget({
    super.key,
    required this.mapController,
    required this.currentLatLng,
    required this.locations,
    required this.locationsWithPhotos,
    required this.onLocationButtonPressed,
    required this.onCameraButtonPressed,
    required this.isNearLocation,
  });

  @override
  Widget build(BuildContext context) {
    final mapBoxToken = dotenv.env['MAPBOX_ACCESS_TOKEN']; // Get map from MapBox
    final markers = <Marker>[
      if (currentLatLng != null)
        Marker(
          point: currentLatLng!,
          builder: (ctx) => const Icon(Icons.person_pin_circle, color: Colors.blue, size: 40),
        ),
    ];

    for (final location in locations) {
      markers.add(
        Marker(
          key: ValueKey('marker_${location.id}'),
          point: LatLng(location.latitude, location.longitude),
          builder: (ctx) => locationsWithPhotos.contains(location.id)
              ? const Icon(Icons.location_on, color: Colors.green, size: 40)
              : const Icon(Icons.location_on, color: Colors.red, size: 40),
        ),
      );
    }

    return Stack(
      children: [
        FlutterMap(
          key: ValueKey('map_${locationsWithPhotos.hashCode}'),
          mapController: mapController,
          options: MapOptions(
            center: currentLatLng ?? const LatLng(48.2082, 16.3738), // Default to Vienna
            zoom: 13.0,
          ),
          children: [
            TileLayer(
              urlTemplate: 'https://api.mapbox.com/styles/v1/mapbox/streets-v11/tiles/{z}/{x}/{y}?access_token=$mapBoxToken',
            ),
            MarkerLayer(
              key: ValueKey('marker_layer_${locationsWithPhotos.hashCode}'),
              markers: markers,
            ),
          ],
        ),
        Positioned(
          bottom: 20,
          right: 20,
          child: Column(
            mainAxisAlignment: MainAxisAlignment.end,
            children: [
              FloatingActionButton( // Initialize Location button
                heroTag: 'locationButton',
                onPressed: onLocationButtonPressed,
                backgroundColor: Colors.blue,
                child: const Icon(Icons.my_location, color: Colors.white),
              ),
              const SizedBox(height: 10),
              if (isNearLocation)
                FloatingActionButton( // Initialize Camera button
                  heroTag: 'cameraButton',
                  onPressed: onCameraButtonPressed,
                  backgroundColor: Colors.green,
                  child: const Icon(Icons.camera_alt, color: Colors.white),
                ),
            ],
          ),
        ),
      ],
    );
  }
}
```

**map_logic.dart** - Handles background logic like granting rewards, calculating distances, uploading photos and checking for [rewards](#rewards)
```dart
import 'dart:math';
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:latlong2/latlong.dart';
import 'package:image_picker/image_picker.dart';
import 'package:mapbox_photo_app/features/map/models/location_model.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

class MapLogic {
  final SupabaseClient _supabaseClient;

  MapLogic(this._supabaseClient);

  double calculateDistance(LatLng point1, LatLng point2) { // Check proximity using GPS data
    const double earthRadius = 6371;
    final double dLat = _toRadians(point2.latitude - point1.latitude);
    final double dLon = _toRadians(point2.longitude - point1.longitude);
    final double a = sin(dLat / 2) * sin(dLat / 2) +
        cos(_toRadians(point1.latitude)) *
            cos(_toRadians(point2.latitude)) *
            sin(dLon / 2) *
            sin(dLon / 2);
    final double c = 2 * atan2(sqrt(a), sqrt(1 - a));
    return earthRadius * c;
  }

  double _toRadians(double degree) {
    return degree * (pi / 180);
  }

  Future<void> uploadPhoto({ 
    required LatLng currentLatLng,
    required Location selectedLocation,
    required BuildContext context,
    required Function(int) onPhotoUploaded,
  }) async {
    final picker = ImagePicker();
    final pickedFile = await picker.pickImage(source: ImageSource.camera);
    if (pickedFile == null) return;

    try {
      File imageFile = File(pickedFile.path);
      final userId = _supabaseClient.auth.currentUser!.id;
      final fileName = '${DateTime.now().millisecondsSinceEpoch}.jpg';
      final filePath = 'user_photos/$userId/$fileName';

      await _supabaseClient.storage.from('photos').upload(filePath, imageFile); // Upload the actual picture to storage
      final photoUrl = _supabaseClient.storage.from('photos').getPublicUrl(filePath);

      final albumName = '${selectedLocation.city}, ${selectedLocation.country}';
      final albumResponse = await _supabaseClient // Get the user album
          .from('albums')
          .select()
          .eq('user_id', userId)
          .eq('name', albumName)
          .maybeSingle();

      int albumId;
      if (albumResponse == null) { // create an album if it does not exist
        final newAlbumResponse = await _supabaseClient
            .from('albums')
            .insert({
              'user_id': userId,
              'name': albumName,
              'description': 'Album for $albumName',
              'city': selectedLocation.city,
              'region': selectedLocation.region,
              'country': selectedLocation.country,
            })
            .select()
            .single();
        albumId = newAlbumResponse['id'];
      } else {
        albumId = albumResponse['id'];
      }

      await _supabaseClient.from('user_photos').insert({ // Add photo "meta" data to reference table
        'user_id': userId,
        'album_id': albumId,
        'location_id': selectedLocation.id,
        'photo_url': photoUrl,
        'latitude': currentLatLng.latitude,
        'longitude': currentLatLng.longitude,
      });

      try {
        await _supabaseClient.from('visited_locations').upsert({ // Update visited locations
          'user_id': userId,
          'location_id': selectedLocation.id.toString(),
        }).eq('user_id', userId).eq('location_id', selectedLocation.id.toString());
      } catch (e) {
        print("Location already visited: $e");
      }

      onPhotoUploaded(selectedLocation.id);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Photo uploaded successfully!')),
      );
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error uploading photo: $e')),
      );
    }
  }

  Future<void> checkAndGrantStickers(String userId, BuildContext context) async { // Check whether the user should be rewarded
    try {
      final rewardsResponse = await _supabaseClient.from('rewards').select();
      final rewards = List<Map<String, dynamic>>.from(rewardsResponse);

      for (final reward in rewards) {
        final requiredLocations = reward['required_locations'];
        final locationType = reward['location_type'];
        final locationValue = reward['location_value'];
        final stickerId = reward['sticker_id'];

        int locationCount = 0;
        if (locationType == 'city') {
          final locationsResponse = await _supabaseClient
              .from('locations')
              .select('id')
              .eq('city', locationValue);
          final locationIds = locationsResponse.map<int>((loc) => loc['id'] as int).toList();
          final visitedResponse = await _supabaseClient
              .from('visited_locations')
              .select()
              .eq('user_id', userId)
              .inFilter('location_id', locationIds);
          locationCount = visitedResponse.length;
        } else if (locationType == 'country') {
          final locationsResponse = await _supabaseClient
              .from('locations')
              .select('id')
              .eq('country', locationValue);
          final locationIds = locationsResponse.map<int>((loc) => loc['id'] as int).toList();
          final visitedResponse = await _supabaseClient
              .from('visited_locations')
              .select()
              .eq('user_id', userId)
              .inFilter('location_id', locationIds);
          locationCount = visitedResponse.length;
        } else if (locationType == 'region') {
          final locationsResponse = await _supabaseClient
              .from('locations')
              .select('id')
              .eq('region', locationValue);
          final locationIds = locationsResponse.map<int>((loc) => loc['id'] as int).toList();
          final visitedResponse = await _supabaseClient
              .from('visited_locations')
              .select()
              .eq('user_id', userId)
              .inFilter('location_id', locationIds);
          locationCount = visitedResponse.length;
        }

        if (locationCount >= requiredLocations) { // If they have visited enough locations add the reward# 
          final existingSticker = await _supabaseClient
              .from('user_stickers')
              .select()
              .eq('user_id', userId)
              .eq('sticker_id', stickerId)
              .maybeSingle();

          if (existingSticker == null) {
            await _supabaseClient.from('user_stickers').insert({
              'user_id': userId,
              'sticker_id': stickerId,
            });
            await _supabaseClient.rpc('update_earned_stickers', params: {
              'user_id': userId,
              'sticker_id': stickerId,
            });
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text('Congratulations! You earned the "${reward['name']}" sticker!')),
            );
          }
        }
      }
    } catch (e) {
      print('Error granting sticker: $e');
    }
  }
}
```

The in the code included _update_earned_stickers_ function is defined as follows:
```sql
BEGIN
  UPDATE profiles
  SET earned_stickers = array_append(earned_stickers, sticker_id)
  WHERE id = user_id AND NOT earned_stickers @> ARRAY[sticker_id];
END;
```

<div>
 <img width="361" height="824" alt="albums" src="https://github.com/user-attachments/assets/3b2bed6c-4b3a-4339-aa6c-2e9782322260" />
 <p><strong>Old version of the AlbumScreen</strong></p>
 <p>Old version that still contains a plus button for adding custom albums</p>
</div>

Once we have taken a picture it gets added to an album which can be viewed in the _AlbumScreen_

**album_screen.dart** - Provides an overview for the existing albums
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/base_state.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/album/screens/album_detail_screen.dart';
import 'package:mapbox_photo_app/features/album/screens/edit_album_screen.dart';

class AlbumScreen extends StatefulWidget {
  const AlbumScreen({super.key});

  @override
  State<AlbumScreen> createState() => _AlbumScreenState();
}

class _AlbumScreenState extends BaseState<AlbumScreen> {
  List<Map<String, dynamic>> _albums = [];
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (isMounted) _loadAlbums();
    });
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    if (mounted) _loadAlbums();
  }

  Future<void> _loadAlbums() async {
    if (isDisposed) return;

    safeSetState(() {
      _isLoading = true;
    });

    try {
      final userId = supabase.auth.currentUser!.id;
      final response = await supabase
            .from('albums')
            .select('''
              *,
              user_photos(count)
            ''')
            .eq('user_id', userId)
            .order('created_at', ascending: false);
      
          final albums = response.map((album) {
            final photoCount = album['user_photos'] != null &&
                              album['user_photos'] is List &&
                              album['user_photos'].isNotEmpty
                ? album['user_photos'][0]['count']
                : 0;
      
            return {
              ...album,
              'photos_count': photoCount,
            };
          }).toList();
      
          safeSetState(() {
            _albums = albums;
            _isLoading = false;
          });
    } catch (e) {
      if (isMounted) {
        safeSetState(() {
          _isLoading = false;
        });
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading albums: $e')),
        );
      }
    }
  }

  Future<void> _deleteAlbum(int index) async {
    if (isDisposed) return;

    final album = _albums[index];
    try {
      final confirmed = await showDialog<bool>(
        context: context,
        builder: (context) => AlertDialog(
          title: const Text('Delete Album'),
          content: const Text('Are you sure you want to delete this album?'),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context, false),
              child: const Text('Cancel'),
            ),
            TextButton(
              onPressed: () => Navigator.pop(context, true),
              child: const Text('Delete', style: TextStyle(color: Colors.red)),
            ),
          ],
        ),
      );

      if (confirmed == true) {
        await supabase.from('albums').delete().eq('id', album['id']);

        _loadAlbums();

        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(content: Text('Album deleted successfully')),
          );
        }
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error deleting album: $e')),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    if (_isLoading && _albums.isEmpty) {
      return const Scaffold(
        body: Center(child: CircularProgressIndicator()),
      );
    }

    return Scaffold(
      appBar: AppBar(
        title: const Text('My Albums'),
        automaticallyImplyLeading: false,
      ),
      body: _albums.isEmpty
          ? const Center(
              child: Text(
                'No albums yet\nTap + to create your first album',
                textAlign: TextAlign.center,
              ),
            )
          : GridView.builder(
              padding: const EdgeInsets.all(8.0),
              gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 2,
                crossAxisSpacing: 8.0,
                mainAxisSpacing: 8.0,
                childAspectRatio: 1.0,
              ),
              itemCount: _albums.length,
              itemBuilder: (context, index) {
                final album = _albums[index];
                return Card(
                  child: InkWell(
                    onTap: () { // open album by tapping on it
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => AlbumDetailScreen(album: album),
                        ),
                      );
                    },
                    onLongPress: () { // Allows deleting album by pressing on it for a longer time
                      showModalBottomSheet(
                        context: context,
                        builder: (context) => Wrap(
                          children: [
                            ListTile(
                              leading: const Icon(Icons.edit),
                              title: const Text('Edit Album'),
                              onTap: () async {
                                Navigator.pop(context);
                                final result = await Navigator.push(
                                  context,
                                  MaterialPageRoute(
                                    builder: (context) => EditAlbumScreen(album: album),
                                  ),
                                );
                                if (result == true) {
                                  _loadAlbums();
                                }
                              },
                            ),
                            ListTile(
                              leading: const Icon(Icons.delete, color: Colors.red),
                              title: const Text('Delete Album', style: TextStyle(color: Colors.red)),
                              onTap: () {
                                Navigator.pop(context);
                                _deleteAlbum(index);
                              },
                            ),
                          ],
                        ),
                      );
                    },
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.stretch,
                      children: [
                        Expanded(
                          child: Container(
                            decoration: BoxDecoration(
                              color: Colors.grey[200],
                              image: album['cover_photo_url'] != null
                                  ? DecorationImage(
                                      image: NetworkImage(album['cover_photo_url']),
                                      fit: BoxFit.cover,
                                    )
                                  : null,
                            ),
                            child: album['cover_photo_url'] == null
                                ? const Center(
                                    child: Icon(Icons.photo_album, size: 40, color: Colors.grey),
                                  )
                                : null,
                          ),
                        ),
                        Padding(
                          padding: const EdgeInsets.all(8.0),
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.stretch,
                            children: [
                              Text(
                                album['name'] ?? 'Unnamed Album',
                                style: Theme.of(context).textTheme.titleSmall,
                                textAlign: TextAlign.center,
                                maxLines: 1,
                                overflow: TextOverflow.ellipsis,
                              ),
                              const SizedBox(height: 4),
                              Text(
                                '${album['photos_count'] ?? 0} photos',
                                style: Theme.of(context).textTheme.bodySmall,
                                textAlign: TextAlign.center,
                              ),
                            ],
                          ),
                        ),
                      ],
                    ),
                  ),
                );
              },
            ),
    );
  }
}
```

The _AlbumDetailScreen_ and the _EditAlbumScreen_ allow for viewing pictures and changing the name and description of the album

**album_detail_screen.dart**
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/album/screens/edit_album_screen.dart';

class AlbumDetailScreen extends StatefulWidget {
  final Map<String, dynamic> album;

  const AlbumDetailScreen({super.key, required this.album});

  @override
  State<AlbumDetailScreen> createState() => _AlbumDetailScreenState();
}

class _AlbumDetailScreenState extends State<AlbumDetailScreen> {
  List<Map<String, dynamic>> _photos = [];
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    _loadPhotos();
  }

  Future<void> _loadPhotos() async {
    try {
      final response = await supabase
          .from('user_photos')
          .select()
          .eq('album_id', widget.album['id'])
          .order('created_at', ascending: false);

      setState(() {
        _photos = List<Map<String, dynamic>>.from(response);
        _isLoading = false;
      });
    } catch (e) {
      setState(() {
        _isLoading = false;
      });
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading photos: $e')),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.album['name'] ?? 'Album'),
        actions: [
          IconButton(
            icon: const Icon(Icons.edit),
            onPressed: () async {
              final result = await Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (context) => EditAlbumScreen(album: widget.album),
                ),
              );
              if (result == true) {
                setState(() {});
              }
            },
          ),
        ],
      ),
      body: _isLoading
          ? const Center(child: CircularProgressIndicator())
          : _photos.isEmpty
              ? const Center(
                  child: Text('No photos in this album yet'),
                )
              : GridView.builder(
                  padding: const EdgeInsets.all(8.0),
                  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                    crossAxisCount: 3,
                    crossAxisSpacing: 8.0,
                    mainAxisSpacing: 8.0,
                    childAspectRatio: 1.0,
                  ),
                  itemCount: _photos.length,
                  itemBuilder: (context, index) {
                    final photo = _photos[index];
                    return Card(
                      child: InkWell(
                        onTap: () {
                          showDialog(
                            context: context,
                            builder: (context) => Dialog(
                              child: Column(
                                mainAxisSize: MainAxisSize.min,
                                children: [
                                  Image.network(photo['photo_url']),
                                  Padding(
                                    padding: const EdgeInsets.all(8.0),
                                    child: Text(
                                      '${photo['city'] ?? ''}, ${photo['country'] ?? ''}',
                                      textAlign: TextAlign.center,
                                    ),
                                  ),
                                ],
                              ),
                            ),
                          );
                        },
                        child: Image.network(
                          photo['photo_url'],
                          fit: BoxFit.cover,
                          loadingBuilder: (context, child, loadingProgress) {
                            if (loadingProgress == null) return child;
                            return const Center(child: CircularProgressIndicator());
                          },
                          errorBuilder: (context, error, stackTrace) {
                            return const Center(
                              child: Icon(Icons.broken_image, color: Colors.grey),
                            );
                          },
                        ),
                      ),
                    );
                  },
                ),
    );
  }
}
```

**edit_album_screen.dart**
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';

class EditAlbumScreen extends StatefulWidget {
  final Map<String, dynamic> album;

  const EditAlbumScreen({super.key, required this.album});

  @override
  State<EditAlbumScreen> createState() => _EditAlbumScreenState();
}

class _EditAlbumScreenState extends State<EditAlbumScreen> {
  late TextEditingController _nameController;
  late TextEditingController _descriptionController;
  bool _isSaving = false;

  @override
  void initState() {
    super.initState();
    _nameController = TextEditingController(text: widget.album['name'] ?? '');
    _descriptionController = TextEditingController(text: widget.album['description'] ?? '');
  }

  @override
  void dispose() {
    _nameController.dispose();
    _descriptionController.dispose();
    super.dispose();
  }

  Future<void> _saveAlbum() async {
    setState(() => _isSaving = true);

    try {
      await supabase
          .from('albums')
          .update({
            'name': _nameController.text,
            'description': _descriptionController.text,
          })
          .eq('id', widget.album['id']);

      if (mounted) {
        Navigator.pop(context, true);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Album updated successfully')),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error updating album: $e')),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isSaving = false);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Edit Album'),
        actions: [
          IconButton(
            icon: const Icon(Icons.save),
            onPressed: _isSaving ? null : _saveAlbum,
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            TextField(
              controller: _nameController,
              decoration: const InputDecoration(
                labelText: 'Album Name',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 16),
            TextField(
              controller: _descriptionController,
              decoration: const InputDecoration(
                labelText: 'Description',
                border: OutlineInputBorder(),
              ),
              maxLines: 3,
            ),
            const SizedBox(height: 24),
            if (_isSaving)
              const Center(child: CircularProgressIndicator())
            else
              ElevatedButton(
                onPressed: _saveAlbum,
                child: const Text('Save Changes'),
              ),
          ],
        ),
      ),
    );
  }
}
```

### Profile Screen and Rewards

As mentioned previously, the user is rewarded for taking a picture at a certain amount of locations in an area, these are PNGs called stickers that get displayed on a user´s _ProfileScreen_ and can be viewed by other users.

**profile_screen.dart** - Here the user can see their stickers, log out or edit their profile
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/core/base_state.dart';
import 'package:mapbox_photo_app/features/auth/bloc/auth_bloc.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';
import 'package:mapbox_photo_app/features/profile/screens/edit_profile_screen.dart';

class ProfileScreen extends StatefulWidget {
  final UserModel user;

  const ProfileScreen({super.key, required this.user});

  @override
  State<ProfileScreen> createState() => _ProfileScreenState();
}

class _ProfileScreenState extends BaseState<ProfileScreen> {
  late UserModel _user;
  List<Map<String, dynamic>> _userStickers = [];
  int _visitedLocationsCount = 0;
  int _followersCount = 0;
  int _followingCount = 0;

  @override
  void initState() {
    super.initState();
    _user = widget.user;
    _followersCount = _user.followers?.length ?? 0;
    _followingCount = _user.following?.length ?? 0;

    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (isMounted) _loadUserData();
    });
  }

  Future<void> _loadUserData() async {
    if (isDisposed) return;

    try {
      await _loadUserStickers();
      await _loadVisitedLocationsCount();
      await _refreshFollowCounts();
    } catch (e) {
      if (isMounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading user data: $e')),
        );
      }
    }
  }

  Future<void> _refreshFollowCounts() async {
    if (isDisposed) return;

    try {
      final response = await supabase
          .from('profiles')
          .select('followers, following')
          .eq('id', _user.id)
          .single();

      safeSetState(() {
        _followersCount = (response['followers'] as List?)?.length ?? 0;
        _followingCount = (response['following'] as List?)?.length ?? 0;
      });
    } catch (e) {
      if (isMounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error refreshing follow counts: $e')),
        );
      }
    }
  }

  Future<void> _loadUserStickers() async {
    if (isDisposed) return;

    try {
      final response = await supabase
          .from('user_stickers')
          .select('''
            sticker_id,
            earned_at,
            stickers:sticker_id (id, name, description, image_url)
          ''')
          .eq('user_id', _user.id)
          .order('earned_at', ascending: false);

      safeSetState(() {
        _userStickers = List<Map<String, dynamic>>.from(response);
      });
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading stickers: $e')),
        );
      }
    }
  }


  Future<void> _loadVisitedLocationsCount() async {
    if (isDisposed) return;

    try {
      final response = await supabase
          .from('visited_locations')
          .select()
          .eq('user_id', _user.id);

      safeSetState(() {
        _visitedLocationsCount = response.length;
      });
    } catch (e) {
      if (isMounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error loading visited locations: $e')),
        );
      }
    }
  }

  Future<void> _refreshUserData() async {
    if (isDisposed) return;

    try {
      final response = await supabase
          .from('profiles')
          .select()
          .eq('id', _user.id)
          .single();

      safeSetState(() {
        _user = UserModel.fromSupabaseUser(
          supabase.auth.currentUser!,
          additionalData: response,
        );
        _followersCount = _user.followers?.length ?? 0;
        _followingCount = _user.following?.length ?? 0;
      });
      await _loadUserData();
    } catch (e) {
      if (isMounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error refreshing user data: $e')),
        );
      }
    }
  }

  Future<void> _logout() async {
    if (isDisposed) return;

    try {
      context.read<AuthBloc>().add(AuthLogoutRequested());
      await supabase.auth.signOut();

      if (isMounted) {
        Navigator.of(context).pushNamedAndRemoveUntil(
          '/',
          (Route<dynamic> route) => false,
        );
      }
    } catch (e) {
      if (isMounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error logging out: $e')),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return RefreshIndicator(
      onRefresh: () async {
        await _refreshUserData();
      },
      child: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.all(16.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Column(
                children: [
                  CircleAvatar(
                    radius: 50,
                    backgroundImage: _user.avatarUrl != null
                        ? NetworkImage(_user.avatarUrl!)
                        : const AssetImage('assets/images/default_avatar.png') as ImageProvider,
                  ),
                  const SizedBox(height: 10),
                  Text(
                    _user.username ?? 'No username',
                    style: Theme.of(context).textTheme.headlineSmall,
                  ),
                  const SizedBox(height: 10),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                    children: [
                      GestureDetector(
                        onTap: () => _refreshFollowCounts(),
                        child: Column(
                          children: [
                            Text(
                              _followersCount.toString(),
                              style: Theme.of(context).textTheme.titleLarge,
                            ),
                            const Text('Followers'),
                          ],
                        ),
                      ),
                      GestureDetector(
                        onTap: () => _refreshFollowCounts(),
                        child: Column(
                          children: [
                            Text(
                              _followingCount.toString(),
                              style: Theme.of(context).textTheme.titleLarge,
                            ),
                            const Text('Following'),
                          ],
                        ),
                      ),
                      Column(
                        children: [
                          Text(
                            _visitedLocationsCount.toString(),
                            style: Theme.of(context).textTheme.titleLarge,
                          ),
                          const Text('Locations'),
                        ],
                      ),
                    ],
                  ),
                  const SizedBox(height: 20),
                  ElevatedButton( // Open the EditProfileScreen
                    onPressed: () async {
                      if (isDisposed) return;
                      final result = await Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => EditProfileScreen(user: _user),
                        ),
                      );
                      if (result == true && isMounted) {
                        await _refreshUserData();
                        ScaffoldMessenger.of(context).showSnackBar(
                          const SnackBar(content: Text('Profile updated!')),
                        );
                      }
                    },
                    child: const Text('Edit Profile'),
                  ),
                  const SizedBox(height: 10),
                  ElevatedButton( // Log out of the app
                    onPressed: _logout,
                    style: ElevatedButton.styleFrom(
                      backgroundColor: Colors.red,
                    ),
                    child: const Text('Logout'),
                  ),
                ],
              ),
              const SizedBox(height: 30),
              const Text(
                'My Stickers',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 10),
              _userStickers.isEmpty
                  ? const Center(
                      child: Padding(
                        padding: EdgeInsets.all(20.0),
                        child: Text('No stickers yet. Explore locations and complete challenges to earn stickers!'),
                      ),
                    )
                  : SizedBox( // Display Stickers
                      height: 180,
                      child: ListView.builder(
                        scrollDirection: Axis.horizontal,
                        itemCount: _userStickers.length,
                        itemBuilder: (context, index) { 
                          final userSticker = _userStickers[index];
                          final sticker = userSticker['stickers'];

                          return Padding(
                            padding: const EdgeInsets.all(8.0),
                            child: Column(
                              children: [
                                Container(
                                  width: 100,
                                  height: 100,
                                  decoration: BoxDecoration(
                                    borderRadius: BorderRadius.circular(10),
                                    image: DecorationImage(
                                      image: NetworkImage(sticker['image_url']),
                                      fit: BoxFit.cover,
                                    ),
                                  ),
                                ),
                                const SizedBox(height: 5),
                                Text(
                                  sticker['name'] ?? 'Sticker',
                                  style: const TextStyle(fontSize: 12),
                                  textAlign: TextAlign.center,
                                ),
                                Text(
                                  'Earned: ${DateTime.parse(userSticker['earned_at']).day}.${DateTime.parse(userSticker['earned_at']).month}.${DateTime.parse(userSticker['earned_at']).year}',
                                  style: const TextStyle(fontSize: 10, color: Colors.grey),
                                ),
                              ],
                            ),
                          );
                        },
                      ),
                    ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**edit_profile_screen.dart** - Allows changing the username and profile picture
```dart
// lib/features/profile/screens/edit_profile_screen.dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';

class EditProfileScreen extends StatefulWidget {
  final UserModel user;

  const EditProfileScreen({super.key, required this.user});

  @override
  State<EditProfileScreen> createState() => _EditProfileScreenState();
}

class _EditProfileScreenState extends State<EditProfileScreen> {
  final _formKey = GlobalKey<FormState>();
  final _usernameController = TextEditingController();
  String? _avatarUrl;
  bool _isLoading = false;

  @override
  void initState() {
    super.initState();
    _usernameController.text = widget.user.username ?? '';
    _avatarUrl = widget.user.avatarUrl;
  }

  Future<void> _pickAvatar() async {
    final picker = ImagePicker();
    final pickedFile = await picker.pickImage(source: ImageSource.gallery);
    if (pickedFile != null) {
      setState(() => _isLoading = true);
      try {
        final fileName = '${DateTime.now().millisecondsSinceEpoch}.jpg';
        final file = File(pickedFile.path);

        await supabase.storage.from('avatars').upload(
          fileName,
          file,
        );

        final avatarUrl = supabase.storage.from('avatars').getPublicUrl(fileName);
        setState(() => _avatarUrl = avatarUrl);
      } catch (e) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error uploading avatar: $e')),
        );
      } finally {
        setState(() => _isLoading = false);
      }
    }
  }

  Future<void> _saveProfile() async {
    if (_formKey.currentState!.validate()) {
      setState(() => _isLoading = true);
      try {
        await supabase.from('profiles').update({
          'username': _usernameController.text.trim(),
          'avatar_url': _avatarUrl,
        }).eq('id', widget.user.id);

        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Profile updated successfully!')),
        );
        Navigator.pop(context, true);
      } catch (e) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error updating profile: $e')),
        );
      } finally {
        setState(() => _isLoading = false);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Edit Profile')),
      body: _isLoading
          ? const Center(child: CircularProgressIndicator())
          : Form(
              key: _formKey,
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Column(
                  children: [
                    GestureDetector(
                      onTap: _pickAvatar,
                      child: CircleAvatar(
                        radius: 50,
                        backgroundImage: _avatarUrl != null
                            ? NetworkImage(_avatarUrl!)
                            : const AssetImage('assets/images/default_avatar.png') as ImageProvider,
                        child: _avatarUrl == null
                            ? const Icon(Icons.camera_alt, size: 40)
                            : null,
                      ),
                    ),
                    const SizedBox(height: 16),
                    TextFormField(
                      controller: _usernameController,
                      decoration: const InputDecoration(labelText: 'Username'),
                      validator: (value) {
                        if (value == null || value.isEmpty) {
                          return 'Please enter a username';
                        }
                        return null;
                      },
                    ),
                    const SizedBox(height: 20),
                    ElevatedButton(
                      onPressed: _saveProfile,
                      child: const Text('Save Changes'),
                    ),
                  ],
                ),
              ),
            ),
    );
  }
}
```

### Viewing Other People´s Stickers

To complete our little social media app, we need to add basic social interactions, for this purpose we will implement a _SearchUsersScreen_ and a _UserProfileScreen_ which will be similar to the own _ProfileScreen_ but with a few key differences. But before we can do so we need to add a view final functions to the _AuthRepository_

**auth_repository.dart** - Functions for follower management
```dart
  Future<void> followUser(String followerId, String followingId) async {
    try {
      await _updateFollowingArray(followerId, followingId, add: true);

      await _updateFollowersArray(followingId, followerId, add: true);

    } catch (e) {
      throw Exception('Failed to follow user: $e');
    }
  }

  Future<void> unfollowUser(String followerId, String followingId) async {
    try {
      await _updateFollowingArray(followerId, followingId, add: false);

      await _updateFollowersArray(followingId, followerId, add: false);
    } catch (e) {
      throw Exception('Failed to unfollow user: $e');
    }
  }

  Future<bool> isFollowing(String followerId, String followingId) async {
    try {
      final response = await supabase
          .from('profiles')
          .select('following')
          .eq('id', followerId)
          .single();

      final following = response['following'] as List?;
      return following != null && following.contains(followingId);
    } catch (e) {
      return false;
    }
  }

  Future<void> _updateFollowingArray(String userId, String targetId, {required bool add}) async {
    try {
      final updateMethod = add ? 'array_append' : 'array_remove';
      await supabase.rpc('update_following_array', params: { // SQL function
        'user_id': userId,
        'target_id': targetId,
        'update_method': updateMethod,
      });
    } catch (e) {
      throw Exception('Failed to update following array: $e');
    }
  }

  Future<void> _updateFollowersArray(String userId, String followerId, {required bool add}) async {
    try {
      final updateMethod = add ? 'array_append' : 'array_remove';
      await supabase.rpc('update_followers_array', params: { // SQL function
        'user_id': userId,
        'follower_id': followerId,
        'update_method': updateMethod,
      });
    } catch (e) {
      throw Exception('Failed to update followers array: $e');
    }
  }

  Future<List<String>> getUserFollowers(String userId) async {
    try {
      final response = await supabase
          .from('profiles')
          .select('followers')
          .eq('id', userId)
          .single();

      return List<String>.from(response['followers'] ?? []);
    } catch (e) {
      return [];
    }
  }

  Future<List<String>> getUserFollowing(String userId) async {
    try {
      final response = await supabase
          .from('profiles')
          .select('following')
          .eq('id', userId)
          .single();

      return List<String>.from(response['following'] ?? []);
    } catch (e) {
      return [];
    }
  }

  Future<bool> userExists(String userId) async {
    try {
      final response = await supabase
          .from('profiles')
          .select('id')
          .eq('id', userId)
          .maybeSingle();
      return response != null;
    } catch (e) {
      return false;
    }
  }

  Future<List<Map<String, dynamic>>> getUserStickers(String userId) async {
    try {
      final response = await supabase
          .from('user_stickers')
          .select('''
            sticker_id,
            earned_at,
            stickers:sticker_id (id, name, description, image_url)
          ''')
          .eq('user_id', userId)
          .order('earned_at', ascending: false);

      return List<Map<String, dynamic>>.from(response);
    } catch (e) {
      throw Exception('Failed to get user stickers: $e');
    }
  }

  Future<Map<String, dynamic>> getUserProfile(String userId) async {
    try {
      final response = await supabase
          .from('profiles')
          .select('''
            *,
            user_stickers(
              sticker_id,
              earned_at,
              stickers:sticker_id(id, name, description, image_url)
            )
          ''')
          .eq('id', userId)
          .single();

      return response;
    } catch (e) {
      throw Exception('Failed to get user profile: $e');
    }
  }
```

The mentioned SQL functions _update_following_array_ and _update_followers_array_ are defined as follows:
```sql
-- update_following_array
BEGIN
  IF update_method = 'array_append' THEN
    UPDATE profiles
    SET following = array_append(following, target_id)
    WHERE id = user_id AND NOT following @> ARRAY[target_id];
  ELSIF update_method = 'array_remove' THEN
    UPDATE profiles
    SET following = array_remove(following, target_id)
    WHERE id = user_id;
  END IF;
END;

-- update_followers_array
BEGIN
  IF update_method = 'array_append' THEN
    UPDATE profiles
    SET followers = array_append(followers, follower_id)
    WHERE id = user_id AND NOT followers @> ARRAY[follower_id];
  ELSIF update_method = 'array_remove' THEN
    UPDATE profiles
    SET followers = array_remove(followers, follower_id)
    WHERE id = user_id;
  END IF;
END;
```

<img width="373" height="836" alt="profile_search" src="https://github.com/user-attachments/assets/ecb8e3be-515b-4ca4-a1ce-56ef82d2bc38" />

**search_user_screen.dart** - Allows the user to look up other people by username and (un)following them
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';
import 'package:mapbox_photo_app/features/auth/repositories/auth_repository.dart';
import 'package:mapbox_photo_app/features/profile/screens/user_profile_screen.dart';

class SearchUsersScreen extends StatefulWidget {
  const SearchUsersScreen({super.key});

  @override
  State<SearchUsersScreen> createState() => _SearchUsersScreenState();
}

class _SearchUsersScreenState extends State<SearchUsersScreen> {
  final _searchController = TextEditingController();
  List<Map<String, dynamic>> _users = [];
  bool _isLoading = false;
  final _authRepository = AuthRepository();
  final String _currentUserId = supabase.auth.currentUser!.id;
  final Map<String, bool> _followLoadingStates = {};

  @override
  void dispose() {
    _searchController.dispose();
    super.dispose();
  }

  Future<void> _searchUsers(String query) async { // User lookup function
    if (query.isEmpty) {
      setState(() {
        _users = [];
        _isLoading = false;
      });
      return;
    }

    setState(() => _isLoading = true);
    try {
      final response = await supabase
          .from('profiles')
          .select()
          .neq('id', _currentUserId)
          .ilike('username', '%$query%')
          .limit(10);

      setState(() {
        _users = response;
        _isLoading = false;
      });
    } catch (e) {
      setState(() => _isLoading = false);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error searching users: $e')),
      );
    }
  }

  Future<void> _toggleFollow(Map<String, dynamic> user) async { // Calls the (un)followUser methods in the AuthRepository
    final userId = user['id'];
    if (userId == _currentUserId) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('You cannot follow yourself')),
      );
      return;
    }

    setState(() => _followLoadingStates[userId] = true);

    try {
      final isFollowing = user['followers'] != null && (user['followers'] as List).contains(_currentUserId);

      if (isFollowing) {
        await _authRepository.unfollowUser(_currentUserId, userId);
      } else {
        await _authRepository.followUser(_currentUserId, userId);
      }

      final updatedUser = await supabase
          .from('profiles')
          .select()
          .eq('id', userId)
          .single();

      setState(() {
        _users[_users.indexWhere((u) => u['id'] == userId)] = updatedUser;
        _followLoadingStates.remove(userId);
      });
    } catch (e) {
      setState(() => _followLoadingStates.remove(userId));
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: $e')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Search Users'),
        automaticallyImplyLeading: false,
     ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(8.0),
            child: TextField( // search field
              controller: _searchController,
              onChanged: _searchUsers,
              decoration: const InputDecoration(
                labelText: 'Search by username',
                prefixIcon: Icon(Icons.search),
                border: OutlineInputBorder(),
              ),
            ),
          ),
          _isLoading
              ? const Expanded(
                  child: Center(child: CircularProgressIndicator()),
                )
              : Expanded( // Returns results
                  child: _users.isEmpty
                      ? const Center(
                          child: Column(
                            mainAxisAlignment: MainAxisAlignment.center,
                            children: [
                              Icon(Icons.search_off, size: 48, color: Colors.grey),
                              SizedBox(height: 16),
                              Text('No users found', style: TextStyle(fontSize: 18)),
                              Text('Try searching for a username', style: TextStyle(color: Colors.grey)),
                            ],
                          ),
                        )
                      : ListView.builder( // Display results
                          itemCount: _users.length,
                          itemBuilder: (context, index) {
                            final user = _users[index];
                            final isFollowing = user['followers'] != null &&
                                              (user['followers'] as List).contains(_currentUserId);

                            return Card(
                              margin: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                              child: ListTile(
                                leading: CircleAvatar(
                                  backgroundImage: user['avatar_url'] != null
                                      ? NetworkImage(user['avatar_url'])
                                      : const AssetImage('assets/images/default_avatar.png') as ImageProvider,
                                ),
                                title: Text(user['username'] ?? 'No username'),
                                subtitle: Text('${user['followers']?.length ?? 0} followers'),
                                trailing: _followLoadingStates[user['id']] == true
                                    ? const SizedBox(
                                        width: 24,
                                        height: 24,
                                        child: CircularProgressIndicator(strokeWidth: 2),
                                      )
                                    : OutlinedButton(
                                        onPressed: () => _toggleFollow(user),
                                        style: OutlinedButton.styleFrom(
                                          side: BorderSide(
                                            color: isFollowing ? Colors.red : Colors.blue,
                                          ),
                                        ),
                                        child: Text(
                                          isFollowing ? 'Unfollow' : 'Follow',
                                          style: TextStyle(
                                            color: isFollowing ? Colors.red : Colors.blue,
                                          ),
                                        ),
                                      ),
                                onTap: () { // Load the user profile when tapped
                                  Navigator.push(
                                    context,
                                    MaterialPageRoute(
                                      builder: (context) => UserProfileScreen(userId: user['id']),
                                    ),
                                  );
                                },
                              ),
                            );
                          },
                        ),
                ),
        ],
      ),
    );
  }
}
```

<img width="376" height="811" alt="other_profile" src="https://github.com/user-attachments/assets/7d4fb27d-ec54-45b3-b009-1ea680ed297e" />

**user_profile_screen.dart** - Used to display a users public information as well as their albums and stickers
```dart
import 'package:flutter/material.dart';
import 'package:mapbox_photo_app/core/utils/supabase_client.dart';
import 'package:mapbox_photo_app/features/auth/models/user_model.dart';

class UserProfileScreen extends StatefulWidget {
  final String userId;

  const UserProfileScreen({super.key, required this.userId});

  @override
  State<UserProfileScreen> createState() => _UserProfileScreenState();
}

class _UserProfileScreenState extends State<UserProfileScreen> {
  late UserModel _user;
  List<Map<String, dynamic>> _userAlbums = [];
  List<Map<String, dynamic>> _userStickers = [];
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    _loadUserData();
  }

  Future<void> _loadUserData() async { // Load the relevant user data
    try {
      setState(() => _isLoading = true);

      final userResponse = await supabase
          .from('profiles')
          .select()
          .eq('id', widget.userId)
          .single();

      final albumsResponse = await supabase
          .from('albums')
          .select()
          .eq('user_id', widget.userId)
          .order('created_at', ascending: false);

      final stickersResponse = await supabase
          .from('user_stickers')
          .select('''
            sticker_id,
            earned_at,
            stickers:sticker_id (id, name, description, image_url)
          ''')
          .eq('user_id', widget.userId)
          .order('earned_at', ascending: false);

      setState(() {
        _user = UserModel.fromSupabaseUser(
          supabase.auth.currentUser!,
          additionalData: userResponse,
        );
        _userAlbums = List<Map<String, dynamic>>.from(albumsResponse);
        _userStickers = List<Map<String, dynamic>>.from(stickersResponse);
        _isLoading = false;
      });
    } catch (e) {
      setState(() => _isLoading = false);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error loading user data: $e')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    if (_isLoading) {
      return const Scaffold(
        body: Center(child: CircularProgressIndicator()),
      );
    }

    return DefaultTabController(
      length: 2,
      child: Scaffold(
        appBar: AppBar(
          title: Text(_user.username ?? 'Profile'),
        ),
        body: Column(
          children: [
            Padding(
              padding: const EdgeInsets.all(16.0),
              child: Column(
                children: [
                  CircleAvatar(
                    radius: 50,
                    backgroundImage: _user.avatarUrl != null
                        ? NetworkImage(_user.avatarUrl!)
                        : const AssetImage('assets/images/default_avatar.png') as ImageProvider,
                  ),
                  const SizedBox(height: 10),
                  Text(
                    _user.username ?? 'No username',
                    style: Theme.of(context).textTheme.headlineSmall,
                  ),
                  const SizedBox(height: 10),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                    children: [
                      Column(
                        children: [
                          Text(
                            '${_user.followers.length}',
                            style: Theme.of(context).textTheme.titleLarge,
                          ),
                          const Text('Followers'),
                        ],
                      ),
                      Column(
                        children: [
                          Text(
                            '${_user.following.length}',
                            style: Theme.of(context).textTheme.titleLarge,
                          ),
                          const Text('Following'),
                        ],
                      ),
                      Column(
                        children: [
                          Text(
                            _userAlbums.length.toString(),
                            style: Theme.of(context).textTheme.titleLarge,
                          ),
                          const Text('Albums'),
                        ],
                      ),
                    ],
                  ),
                ],
              ),
            ),
            const TabBar( // Allow for selecting whether to view albums or stickers
              tabs: [
                Tab(text: 'Albums', icon: Icon(Icons.photo_album)),
                Tab(text: 'Stickers', icon: Icon(Icons.stars)),
              ],
            ),
            Expanded(
              child: TabBarView(
                children: [
                  _userAlbums.isEmpty // Display albums
                      ? const Center(child: Text('No albums yet.'))
                      : GridView.builder(
                          padding: const EdgeInsets.all(8.0),
                          gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                            crossAxisCount: 2,
                            crossAxisSpacing: 8.0,
                            mainAxisSpacing: 8.0,
                            childAspectRatio: 1.0,
                          ),
                          itemCount: _userAlbums.length,
                          itemBuilder: (context, index) {
                            final album = _userAlbums[index];
                            return Card(
                              child: InkWell(
                                onTap: () {
                                  Navigator.push(
                                    context,
                                    MaterialPageRoute(
                                      builder: (context) => AlbumDetailScreen(album: album),
                                    ),
                                  );
                                },
                                child: Column(
                                  crossAxisAlignment: CrossAxisAlignment.stretch,
                                  children: [
                                    Expanded(
                                      child: Container(
                                        decoration: BoxDecoration(
                                          image: DecorationImage(
                                            image: album['cover_photo_url'] != null
                                                ? NetworkImage(album['cover_photo_url'])
                                                : const AssetImage('assets/images/default_album_cover.png') as ImageProvider,
                                            fit: BoxFit.cover,
                                          ),
                                        ),
                                      ),
                                    ),
                                    Padding(
                                      padding: const EdgeInsets.all(8.0),
                                      child: Text(
                                        album['name'] ?? 'Unnamed Album',
                                        style: Theme.of(context).textTheme.titleSmall,
                                        textAlign: TextAlign.center,
                                      ),
                                    ),
                                  ],
                                ),
                              ),
                            );
                          },
                        ),

                  _userStickers.isEmpty // Display stickers
                      ? const Center(child: Text('No stickers yet.'))
                      : GridView.builder(
                          padding: const EdgeInsets.all(8.0),
                          gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                            crossAxisCount: 3,
                            crossAxisSpacing: 8.0,
                            mainAxisSpacing: 8.0,
                            childAspectRatio: 1.0,
                          ),
                          itemCount: _userStickers.length,
                          itemBuilder: (context, index) {
                            final userSticker = _userStickers[index];
                            final sticker = userSticker['stickers'];
                            return Card(
                              child: Column(
                                children: [
                                  Expanded(
                                    child: Container(
                                      decoration: BoxDecoration(
                                        image: DecorationImage(
                                          image: NetworkImage(sticker['image_url']),
                                          fit: BoxFit.contain,
                                        ),
                                      ),
                                    ),
                                  ),
                                  Padding(
                                    padding: const EdgeInsets.all(4.0),
                                    child: Text(
                                      sticker['name'] ?? 'Sticker',
                                      style: Theme.of(context).textTheme.bodySmall,
                                      textAlign: TextAlign.center,
                                    ),
                                  ),
                                ],
                              ),
                            );
                          },
                        ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// Custom minimalist AlbumDetailScreen without editing functionalities
class AlbumDetailScreen extends StatelessWidget { 
  final Map<String, dynamic> album;

  const AlbumDetailScreen({super.key, required this.album});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(album['name'] ?? 'Album'),
      ),
      body: FutureBuilder(
        future: supabase
            .from('user_photos')
            .select()
            .eq('album_id', album['id'])
            .order('created_at', ascending: false),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          if (!snapshot.hasData || snapshot.data!.isEmpty) {
            return const Center(child: Text('No photos in this album.'));
          }

          final photos = snapshot.data as List<dynamic>;

          return GridView.builder(
            padding: const EdgeInsets.all(8.0),
            gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 3,
              crossAxisSpacing: 8.0,
              mainAxisSpacing: 8.0,
              childAspectRatio: 1.0,
            ),
            itemCount: photos.length,
            itemBuilder: (context, index) {
              final photo = photos[index];
              return Card(
                child: Image.network(
                  photo['photo_url'],
                  fit: BoxFit.cover,
                  loadingBuilder: (BuildContext context, Widget child, ImageChunkEvent? loadingProgress) {
                    if (loadingProgress == null) return child;
                    return Center(
                      child: CircularProgressIndicator(
                        value: loadingProgress.expectedTotalBytes != null
                            ? loadingProgress.cumulativeBytesLoaded / loadingProgress.expectedTotalBytes!
                            : null,
                      ),
                    );
                  },
                ),
              );
            },
          );
        },
      ),
    );
  }
}
```

## Explanations
### Blocs <a name="blocs"></a>

_Bloc_ is a state management pattern that helps you:

- Handle Events (e.g., user taps "Upload Photo" or "Login").
- Process Logic (e.g., validate input, call Supabase/MapBox APIs).
- Emit States (e.g., "Loading", "Success", "Error") to update the UI.

### Rewards

_Rewards_ are defined directly in the database and are currently a png called _sticker_ in the code. To get a reward a user must visit a predefined amount of locations in an area and take pictures there.
