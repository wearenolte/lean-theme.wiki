LEAN Theme ships with [Timber](https://github.com/timber/timber/wiki) to aid with integration. Using Timber you can render any pattern whilst feeding in the required data. For example, a _flexible_ page template is rendered as follows:

```php
use Timber\Timber;

$data = Timber::get_context();
$data['post'] = \LeanNs\Patterns::get_post();

get_header();

Timber::render( 'templates/page-flexible.twig', $data );

get_footer();
```

Let's break this down:
* `Timber::get_context()` gets some standard data from WordPress, per the [documentation](https://github.com/timber/timber/wiki/Timber-docs#get_context).
* `\LeanNs\Patterns::get_post()` returns the regular [Timber::get_posts()](https://github.com/timber/timber/wiki/Timber-docs#get_posts) data with all the post's ACF fields added in. It also renders any shortcodes in the post's content.
* `Timber::render()` renders the template per the [documentation](https://github.com/timber/timber/wiki/Timber-docs#render).

You will need to add additional data required by the template to the `$data` variable if it's not already there (e.g. if you need a menu).

It is important that your patterns use the same data structure and naming conventions as the Timber data, this way they will integrate seamlessly.

