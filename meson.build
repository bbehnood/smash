project(
  'smash',
  'c',
  version: '0.1.0',
  license: 'Apache-2.0',
  meson_version: '>=1.3.0',
  default_options: [
    'c_std=c23',
    'warning_level=3',
    'buildtype=debug',
    'b_ndebug=if-release',
    'default_library=static',
  ],
)

cc = meson.get_compiler('c')

add_project_arguments(
  cc.get_supported_arguments(
    '-Wshadow',
    '-Wconversion',
    '-Wmissing-prototypes',
    '-Wstrict-prototypes',
    '-Wvla',
  ),
  language: 'c',
)

smash_exe = executable(
  'smash',
  'src/main.c',
  install: true,
)
