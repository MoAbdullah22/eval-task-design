# edyn is built with clang: GCC 12 rejects settings.hpp.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential clang cmake ninja-build curl ca-certificates git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN set -eux; \
    mkdir -p /tmp/deps && cd /tmp/deps; \
    curl -fsSL --retry 5 --retry-connrefused --retry-delay 3 -o entt.tar.gz https://github.com/skypjack/entt/archive/refs/tags/v3.15.0.tar.gz; \
    curl -fsSL --retry 5 --retry-connrefused --retry-delay 3 -o gtest.tar.gz https://github.com/google/googletest/archive/refs/tags/v1.16.0.tar.gz; \
    echo "01466fcbf77618a79b62891510c0bbf25ac2804af5751c84982b413852234d66  entt.tar.gz" | sha256sum -c -; \
    echo "78c676fc63881529bf97bf9d45948d905a66833fbfa5318ea2cd7478cb98f399  gtest.tar.gz" | sha256sum -c -; \
    tar xzf entt.tar.gz && tar xzf gtest.tar.gz; \
    cmake -S entt-3.15.0 -B entt-build -G Ninja -DCMAKE_BUILD_TYPE=Release -DENTT_INSTALL=ON; \
    cmake --install entt-build; \
    cmake -S googletest-1.16.0 -B gtest-build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_GMOCK=OFF; \
    cmake --build gtest-build -j 2; \
    cmake --install gtest-build; \
    cd / && rm -rf /tmp/deps

COPY . .

RUN cmake -S /app -B /app/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++ \
        -DEDYN_BUILD_TESTS=ON -DEDYN_BUILD_EXAMPLES=OFF -DEDYN_INSTALL=OFF \
    && cmake --build /app/build -j 2 \
    && chmod -R a+rwX /app

CMD ["/bin/bash"]
