[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_hid_element/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_element/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_element/blob/main/LICENSE.md)

# cpp-osx-iokit_hid_element

A wrapper of `IOHIDElementRef`.

## Requirements

cpp-osx-iokit_hid_element depends the following classes.

- [pqrs::cf::cf_ptr](https://github.com/pqrs-org/cpp-cf-cf_ptr)
- [pqrs::cf::string](https://github.com/pqrs-org/cpp-cf-string)
- [pqrs::hid](https://github.com/pqrs-org/cpp-hid)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
