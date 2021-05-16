Simple [tree data structure](https://en.wikipedia.org/wiki/Tree_(data_structure)) for GameMaker Studio.

**It doesn't draw the data structure on the screen, it's just a data structure like ds_list or ds_map.**

Visual representation of tree data structure

![tree_node_types](https://github.com/dmi7ry/ds_tree/wiki/images/tree_node_types.png)

# Function list

## Basic

### ds_tree_create(id)

This function is used to create a new ds_tree and will return its id which is then used to access the data structure in all other ds_tree functions.

### [[ds_tree_add(node, name, value, [is_node])|ds_tree_add]]
### ds_tree_add_tree(target_node, node)
### ds_tree_clear(tree)
### [[ds_tree_cut_node(node)|ds_tree_cut_node]]
### [[ds_tree_destroy(id, [only_clear])|ds_tree_destroy]]
### ds_tree_find_name(tree, name)
### ds_tree_find_value(tree, name)
### [[ds_tree_height(tree)|ds_tree_height]]
### [[ds_tree_insert_node()|ds_tree_insert_node]]
### [[ds_tree_size()|ds_tree_size]]
### [[ds_tree_split_node()|ds_tree_split_node]]

## Properties

### ds_tree_property_childs(tree, [new_value])
### ds_tree_property_is_node(tree, [new_value])
### ds_tree_property_name(tree, [new_value])
### ds_tree_property_parent(tree, [new_value])
### ds_tree_property_value(tree, [new_value])

## Extra

### ds_tree_destroy_childs()
### ds_tree_get_ids()
### ds_tree_is_last_child(index)
### ds_tree_print(tree)
### ds_tree_to_array(tree)
### ds_tree_to_string(tree)
### ds_tree_print_values(node, level)
### [[ds_tree_to_DOT(tree, [colored])|ds_tree_to_dot]]
### ds_tree_print_DOT(tree, [colored])

## Reference counter for data structures

### rc_initialize()
### rc_flush()
### rc_list_create()
### rc_list_destroy(map)
### rc_list_size()
### rc_map_create()
### rc_map_destroy(map)
### rc_map_size()
### rc_print_state()
