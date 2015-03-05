FusionMVVM is a toolkit made for WPF, and provides some easy-to-use features for creating MVVM applications, with focus on dependency injection and loosely-coupled design.

## Page status

Each page in the Wiki has a status. This indicates whether the page is up-to-date or needs more work.

![Status](https://img.shields.io/badge/status-work_in_progress-red.svg?style=flat)
![Status](https://img.shields.io/badge/status-near_complete-yellow.svg?style=flat)
![Status](https://img.shields.io/badge/status-up_to_date-brightgreen.svg?style=flat)

- If the page is newly created or missing documentation, it has a red status.
- Yellow status means that the page needs minor changes before it's up-to-date.
- And finally a green status indicates the page is up-to-date.

## Features
- ViewModelBase
- ModelBase
- Ioc container
- WindowLocator
- RelayCommand

## Planned features
- ~~ViewModelLocator~~
- EventAggregator with WeakReferences
- Generic RelayCommand
- EventToCommand

## Branch naming conventions
Branch names should be prefixed with a group name. This could be a new feature `feature/new-stuff` or a bugfix `bug/issue-42`.

**Group names**
- `feature` Features I'm adding, expanding or refactoring.
- `bug` Bug fixes.
- `test` Throwaway branch created to experiment or test.