project('boost-mp11', 'cpp',
  version: '1.91.0',
  meson_version: '>=1.1.0',
  default_options: ['cpp_std=c++11'],
  license: 'BSL-1.0',
)

mp11_inc = include_directories('include')

mp11_dep = declare_dependency(
  include_directories: mp11_inc,
)

install_subdir('include/boost', install_dir: get_option('includedir'))

pkg = import('pkgconfig')
pkg.generate(
  name: 'boost-mp11',
  description: 'Boost.Mp11, a C++11 metaprogramming library',
  version: meson.project_version(),
)

if not meson.is_subproject() and get_option('build_testing')
  subdir('test')
endif
