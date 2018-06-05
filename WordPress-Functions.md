## Add theme support
#### >> Dynamic WordPress Titles
Remove the <title> tag from your header.
```
// Create Proper WordPress Titles
add_theme_support( 'title-tag' );
```
#### >> Featured Images
```
add_theme_support( 'post-thumbnails' );
```
#### >> Search Form
```
add_theme_support( 'html5', array( 'search-form' ) );
```

## Navigation Menus
#### Register Menu and Menus
```
// Register Menu 
function register_my_menu() {
  register_nav_menu('my-menu-id',__( 'Navigation Menu' ));
}

// Register Menus 
function register_my_menu() {
  register_nav_menus(
    array(
      'header-menu' => __( 'Header Menu' ),
      'extra-menu' => __( 'Extra Menu' )
    )
  );
}

add_action( 'init', 'register_my_menu' );
```

#### Display Menus on Theme

````
wp_nav_menu( array( 'theme_location' => 'nav-menu' ) ); 
````

#### Different menus for logged-in users

```
wp_nav_menu( array(
    'theme_location' => is_user_logged_in() ? 'logged-in-menu' : 'logged-out-menu'
) );
```
