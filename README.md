## Конфигурация
для сборки с библиотеками, установленными с помощью vcpkg добавляем при генерации проекта сборки переменную cmake
с помощью параметра -D
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
