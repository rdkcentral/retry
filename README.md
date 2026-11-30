# retry

retry provides simple task retry logic.

[![Build Status](https://github.com/rdkcentral/retry/workflows/CI/badge.svg)](https://github.com/rdkcentral/retry/actions)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/retry/blob/main/LICENSE)
[![GitHub release](https://img.shields.io/github/release/rdkcentral/retry.svg)](https://github.com/rdkcentral/retry/releases)
[![PkgGoDev](https://pkg.go.dev/badge/github.com/rdkcentral/retry)](https://pkg.go.dev/github.com/rdkcentral/retry)

> [!NOTE]
> This repository moved from [xmidt-org/retry](https://github.com/xmidt-org/retry).
> The Go module path is now `github.com/rdkcentral/retry`. To migrate, change
> imports of `github.com/xmidt-org/retry` to `github.com/rdkcentral/retry`.

## Summary

retry provides simple ways of executing tasks with configurable retry semantics.  A focus is place on external configuration driving the retry behavior.  Tasks may be executed without retries, with a constant interval between retries, or using an exponential backoff.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Install](#install)
- [Contributing](#contributing)

## Code of Conduct

This project and everyone participating in it are governed by the [XMiDT Code Of Conduct](https://xmidt.io/docs/community/code_of_conduct/). 
By participating, you agree to this Code.

## Install

go get -u github.com/rdkcentral/retry

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md).
