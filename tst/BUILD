# Copyright (c) 2018 Dustin Toff
# Licensed under Apache License v2.0

load("@rules_cc//cc:defs.bzl", "cc_test")
load("//:internal.bzl", "CC_WARNINGS")

cc_test(
    name = "unit_tests",
    timeout = "short",
    srcs = glob(["**/*.cc"]),
    copts = CC_WARNINGS,
    deps = [
        "//:ahoy_internal",
        "@googletest//:gtest_main",
    ],
)
