It is easy to add cache option into a view. 

Here is an example:

    array(
        'regex' => '#^/(?P<modelId>\d+)$#',
        'model' => 'Pluf_Views',
        'method' => 'getObject',
        'http-method' => 'GET',
        // Cache apram
        'cacheable' => true,
        'revalidate' => false,
        'intermediate_cache' => true,
        'max_age' => 100
    )

## Cacheable

## Revalidate

## Intermediate cache

## Max age


