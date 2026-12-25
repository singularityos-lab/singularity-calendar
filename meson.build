project('singularity-calendar', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-calendar"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)
  gnome = import('gnome')

  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  soup_dep = dependency('libsoup-3.0')
  json_dep = dependency('json-glib-1.0')
  math_dep = meson.get_compiler('c').find_library('m')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  subdir('legacy/ui')

  resources = gnome.compile_resources(
    'singularity-calendar-resources',
    'legacy/resources/dev.sinty.calendar.gresource.xml',
    source_dir: [meson.current_source_dir() / 'legacy', meson.current_build_dir() / 'legacy'],
    dependencies: main_ui
  )

  sources = files(
    'legacy/src/main.vala',
    'legacy/src/window.vala',
    'legacy/src/calendar_bus.vala',
    'legacy/src/app.vala',
    'legacy/src/agent_intents.vala',
    'legacy/src/event_store.vala',
    'legacy/src/recurrence_editor.vala',
    'legacy/src/event_editor.vala',
    'legacy/src/event_details.vala',
    'legacy/src/invitations.vala',
    'legacy/src/search.vala',
  )

  executable('singularity-calendar',
    sources + [resources],
    dependencies: [gtk_dep, gee_dep, soup_dep, json_dep, libsingularity_dep, math_dep],
    install: true
  )

  shared_module('singularity-calendar-widget',
    files('legacy/widget/upcoming_widget.vala'),
    dependencies: [gtk_dep, gee_dep, soup_dep, json_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
  shared_module('singularity-calendar-card',
    files('legacy/card/agent_card.vala'),
    dependencies: [gtk_dep, gee_dep, json_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'cards'
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-calendar', check: true)
  custom_target('singularity-calendar',
    output: 'singularity-calendar',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-calendar',
              '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-calendar',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

foundation_widget = get_option('foundation_widget')

if not get_option('legacy_vala') and foundation_widget == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
  widget_bundle = custom_target('widget-bundle',
    output: 'widget-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
              '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('widget-module',
    input: widget_bundle,
    output: 'libsingularity-calendar-widget.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_calendar_widget.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif not get_option('legacy_vala')
  install_data(foundation_widget,
    rename: 'libsingularity-calendar-widget.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
endif

foundation_card = get_option('foundation_card')

if not get_option('legacy_vala') and foundation_card == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'card', check: true)
  card_bundle = custom_target('card-bundle',
    output: 'card-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'card',
              '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('card-module',
    input: card_bundle,
    output: 'libsingularity-calendar-card.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_calendar_card.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'cards'
  )
elif not get_option('legacy_vala')
  install_data(foundation_card,
    rename: 'libsingularity-calendar-card.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'cards'
  )
endif

install_data('widget/dev.sinty.calendar.upcoming.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('card/dev.sinty.calendar.card',
  install_dir: get_option('datadir') / 'singularity' / 'cards'
)

install_data('data/capabilities/dev.sinty.Calendar1.ini', 'data/capabilities/dev.sinty.Collab.Event1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/search-providers/dev.sinty.calendar.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.calendar.service.in',
  output: 'dev.sinty.calendar.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.calendar.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.calendar.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.calendar.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.calendar.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.calendar.iride',
    depend_files: files(
      'data/icons/iride/layers/anelli.svg',
      'data/icons/iride/layers/foglio.svg',
      'data/icons/iride/layers/giorni.svg',
      'data/icons/iride/layers/giorno-0.svg',
      'data/icons/iride/layers/giorno-1.svg',
      'data/icons/iride/layers/giorno-10.svg',
      'data/icons/iride/layers/giorno-2.svg',
      'data/icons/iride/layers/giorno-3.svg',
      'data/icons/iride/layers/giorno-4.svg',
      'data/icons/iride/layers/giorno-5.svg',
      'data/icons/iride/layers/giorno-6.svg',
      'data/icons/iride/layers/giorno-7.svg',
      'data/icons/iride/layers/giorno-8.svg',
      'data/icons/iride/layers/giorno-9.svg',
      'data/icons/iride/layers/testata.svg',
      'data/icons/iride/layers/titolo-e-fori.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
