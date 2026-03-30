# Copyright 2024 Peter Dimov
# Distributed under the Boost Software License, Version 1.0.
# See accompanying file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt

boost_dep = dependency('boost', required: false)

if not boost_dep.found()
  warning('Boost not found; skipping tests')
  subdir_done()
endif

test_deps = [mp11_dep, boost_dep]

# Compile-only tests (no test() registration — just verify compilation succeeds)
compile_tests = [
  # include-only
  'mp11',
  'complex_h',
  # utility
  'mp_compose_sf',
  # tuple
  'tuple_for_each_cx',
  'tuple_apply_cx',
  'construct_from_tuple_cx',
  'tuple_transform_cx',
]

foreach t : compile_tests
  executable(t, t + '.cpp', dependencies: test_deps)
endforeach

# Run tests — compile and execute, expected exit 0

# list
list_tests = [
  'mp_size',
  'mp_size_2',
  'mp_empty',
  'mp_empty_2',
  'mp_assign',
  'mp_assign_2',
  'mp_clear',
  'mp_clear_2',
  'mp_front',
  'mp_front_2',
  'mp_pop_front',
  'mp_pop_front_2',
  'mp_second',
  'mp_second_2',
  'mp_third',
  'mp_third_2',
  'mp_push_front',
  'mp_push_front_2',
  'mp_push_back',
  'mp_push_back_2',
  'mp_rename',
  'mp_rename_2',
  'mp_append',
  'mp_append_2',
  'mp_append_3',
  'mp_append_sf',
  'mp_replace_front',
  'mp_replace_front_2',
  'mp_replace_second',
  'mp_replace_second_2',
  'mp_replace_third',
  'mp_replace_third_2',
  'mp_apply_q',
  'mp_apply_q_sf',
  'mp_is_list',
  'mp_list_c',
  'mp_transform_front',
  'mp_transform_front_2',
  'mp_transform_second',
  'mp_transform_second_2',
  'mp_transform_third',
  'mp_transform_third_2',
  'mp_list_v',
  'mp_rename_v',
  'mp_is_value_list',
]

# algorithm
algorithm_tests = [
  'mp_transform',
  'mp_transform_2',
  'mp_transform_q',
  'mp_transform_q_2',
  'mp_transform_sf',
  'mp_transform_if',
  'mp_transform_if_q',
  'mp_filter',
  'mp_fill',
  'mp_fill_2',
  'mp_count',
  'mp_count_if',
  'mp_count_if_q',
  'mp_contains',
  'mp_starts_with',
  'mp_starts_with_sf',
  'mp_repeat',
  'mp_repeat_2',
  'mp_repeat_3',
  'mp_product',
  'mp_drop',
  'mp_drop_2',
  'mp_iota',
  'mp_iota_2',
  'mp_at',
  'mp_at_2',
  'mp_at_sf',
  'mp_take',
  'mp_take_2',
  'mp_slice',
  'mp_slice_2',
  'mp_replace',
  'mp_replace_if',
  'mp_replace_if_q',
  'mp_copy_if',
  'mp_copy_if_q',
  'mp_remove',
  'mp_remove_if',
  'mp_remove_if_q',
  'mp_partition',
  'mp_partition_q',
  'mp_sort',
  'mp_sort_q',
  'mp_find',
  'mp_find_if',
  'mp_find_if_q',
  'mp_reverse',
  'mp_fold',
  'mp_fold_q',
  'mp_fold_q_sf',
  'mp_reverse_fold',
  'mp_reverse_fold_q',
  'mp_unique',
  'mp_unique_if',
  'mp_unique_if_q',
  'mp_all_of',
  'mp_all_of_q',
  'mp_any_of',
  'mp_any_of_q',
  'mp_none_of',
  'mp_none_of_q',
  'mp_replace_at',
  'mp_replace_at_c',
  'mp_for_each',
  'mp_insert',
  'mp_insert_2',
  'mp_erase',
  'mp_erase_2',
  'mp_with_index',
  'mp_with_index_cx',
  'mp_from_sequence',
  'mp_from_sequence_2',
  'mp_from_sequence_3',
  'mp_min_element',
  'mp_min_element_2',
  'mp_min_element_q',
  'mp_min_element_q_2',
  'mp_max_element',
  'mp_max_element_2',
  'mp_max_element_q',
  'mp_max_element_q_2',
  'mp_nth_element',
  'mp_nth_element_q',
  'mp_back',
  'mp_back_2',
  'mp_pop_back',
  'mp_pop_back_2',
  'mp_flatten',
  'mp_rotate_left',
  'mp_rotate_right',
  'mp_power_set',
  'mp_partial_sum',
  'mp_iterate',
  'mp_pairwise_fold',
  'mp_pairwise_fold_q',
  'mp_sliding_fold',
  'mp_sliding_fold_q',
  'mp_intersperse',
  'mp_split',
  'mp_join',
]

# integral
integral_tests = [
  'integral',
  'mp_value',
]

# utility
utility_tests = [
  'mp_identity',
  'mp_inherit',
  'mp_if',
  'mp_if_sf',
  'mp_eval_if',
  'mp_eval_if_sf',
  'mp_valid',
  'mp_defer',
  'mp_quote',
  'mp_invoke_q',
  'mp_invoke_q_sf',
  'mp_quote_trait',
  'mp_cond',
  'mp_cond_sf',
  'mp_not_fn',
  'mp_eval_if_not',
  'mp_eval_or',
  'mp_compose',
  'mp_valid_and_true',
]

# integer_sequence
integer_sequence_tests = [
  'integer_sequence',
]

# tuple
tuple_tests = [
  'tuple_for_each',
  'tuple_apply',
  'construct_from_tuple',
  'tuple_transform',
  'tuple_transform_2',
]

# set
set_tests = [
  'mp_set_contains',
  'mp_set_push_back',
  'mp_set_push_front',
  'mp_is_set',
  'mp_set_union',
  'mp_set_union_sf',
  'mp_set_difference',
  'mp_set_difference_sf',
  'mp_set_intersection',
  'mp_set_intersection_sf',
]

# function
function_tests = [
  'mp_all',
  'mp_all_2',
  'mp_and',
  'mp_any',
  'mp_any_2',
  'mp_or',
  'mp_same',
  'mp_plus',
  'mp_less',
  'mp_min',
  'mp_max',
  'mp_similar',
]

# map
map_tests = [
  'mp_map_find',
  'mp_map_find_2',
  'mp_map_find_3',
  'mp_map_find_4',
  'mp_map_contains',
  'mp_map_insert',
  'mp_map_replace',
  'mp_map_erase',
  'mp_map_update',
  'mp_map_update_q',
  'mp_map_keys',
  'mp_is_map',
]

# bind
bind_tests = [
  'mp_bind',
  'mp_bind_q',
  'mp_bind_front',
  'mp_bind_back',
]

# lambda
lambda_tests = [
  'mp_lambda',
]

# mpl (requires Boost.MPL)
mpl_tests = [
  'mpl',
  'mpl_list',
  'mpl_tuple',
]

# version
version_tests = [
  'version',
  'mp11_version',
  'list_version',
  'algorithm_version',
  'integral_version',
  'utility_version',
  'function_version',
  'map_version',
  'set_version',
  'bind_version',
  'integer_sequence_version',
  'tuple_version',
  'mpl_version',
]

run_tests = (
  list_tests
  + algorithm_tests
  + integral_tests
  + utility_tests
  + integer_sequence_tests
  + tuple_tests
  + set_tests
  + function_tests
  + map_tests
  + bind_tests
  + lambda_tests
  + mpl_tests
  + version_tests
)

foreach t : run_tests
  exe = executable(t, t + '.cpp', dependencies: test_deps)
  test(t, exe)
endforeach
