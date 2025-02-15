## Registering Custom Queries of Type "Other"

To register a custom query of type "Other" in the Bricks Builder, you can use the `Query_Registry::set()` method. Here's a step-by-step guide:

1. **Define the Query:** First, define the custom query by providing a unique name, a label for the query, and a callback function that constructs the query arguments based on custom logic.

2. **Set Query Type to Other:** Specify the query type as `Query_Type::Other`. This type is used for queries that do not fit the standard post, term, or user queries.

3. **Customize Query Settings:** Optionally, you can customize the query settings, like disabling wp grid builder support.

Here is a generic example of registering a custom query:

```php
Query_Registry::set(
    'custom_query_name', // Query name
    'Custom Query Label', // Query label
    function( array $args, \Bricks\Query $query_obj, Query $query ) { // Callback for query args
        
        // Placeholder return, replace with actual logic
        $data = get_custom_data();
        return $data;

    },
    Query_Type::Other
)->wpgb( false )->per_page_control( false );
```

## Retrieving the object
To retrieve the loop object for the registered custom query in Bricks, you can use:

```php
$loop_obj = $GLOBALS[ 'query-name_obj' ];
```
The 'query-name' part has to be replaced with the name of your query.

This enables you to integrate custom data sources or complex queries into your Bricks Builder layouts, providing greater flexibility and customization for your website projects.