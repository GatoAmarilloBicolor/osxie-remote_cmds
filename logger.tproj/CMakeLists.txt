project(logger)

add_osxie_executable(logger logger.c)

target_compile_definitions(logger PRIVATE
	__FBSDID=__RCSID
)

target_compile_options(logger PRIVATE
	-mdynamic-no-pic
)

target_link_options(logger PRIVATE
	-Wl,-dead_strip
)

install(TARGETS logger DESTINATION libexec/osxie/usr/bin)
install(FILES logger.1 DESTINATION libexec/osxie/usr/share/man/man1)
