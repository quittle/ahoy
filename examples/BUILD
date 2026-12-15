# Copyright (c) 2018 Dustin Toff
# Licensed under Apache License v2.0

load("@rules_cc//cc:defs.bzl", "cc_binary")
load("//:internal.bzl", "CC_WARNINGS")

cc_binary(
    name = "sample",
    srcs = ["sample_main.cc"],
    copts = CC_WARNINGS,
    deps = ["//:ahoy"],
)
