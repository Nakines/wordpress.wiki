/**
 * Load Smart Device Version
 */

`//version mobile`
`add_filter('template_include', 'load_custom_template');`
`function load_custom_template($template) {`
  `if( wp_is_mobile() && is_front_page() && is_page_template( 'template-home.php' )) {`
       `$mobile_subscribers = get_template_directory() . '-child/template-mobile.php'; `
        `return $mobile_subscribers; `
   `}`

     `if( wp_is_mobile() && is_front_page() && is_page_template( 'template-home_Group3highlight.php' )) {`
       `$mobile_subscribers = get_template_directory() . '-child/template-mobile.php'; `
        `return $mobile_subscribers; `
   `}`

   `elseif( wp_is_mobile() && is_front_page() && is_page_template( 'template-edition-jeux.php' )) {`
       `$mobile_game = get_template_directory() . '-child/template-mobile-jeux.php'; `
        `return $mobile_game; `
   `}`
   `else {`
        `return $template;`
   `}`
`}`