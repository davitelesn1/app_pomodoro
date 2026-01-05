# Copilot instructions for this Flutter repo

## Goals
- Prefer small, testable changes.
- Keep code idiomatic Dart/Flutter.
- Avoid adding new dependencies unless asked.

## Flutter/Dart conventions
- Use lutter analyze and keep it clean.
- Use dart format (VS Code format on save is enabled).
- Prefer const constructors/widgets when possible.
- Keep widget trees readable (extract widgets when deeply nested).

## State management
- If MobX is used:
  - Mutate observables only inside actions (@action or unInAction).
  - For codegen stores, keep stores under lib/stores/ and run build_runner with dart run build_runner build --delete-conflicting-outputs.

## File organization
- UI: lib/pages/, lib/widgets/
- State: lib/stores/
- Utils: lib/utils/

## When unsure
- Ask 1-2 clarifying questions (platform, target device, desired behavior).
