<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# Keeping Adaptive across BookedOS updates

This fork keeps Adaptive independent of Reader V2. For a normal update, merge the upstream release into a new branch off this fork's main. Git retains the changes already in the fork. Only reapply patches if you start from clean upstream source.

## Reapply to clean upstream source

From a clone of this fork, fetch the release and make a separate worktree. Replace `main` in the fetch command with a release tag if you want a specific version.

```sh
git fetch https://github.com/bookedos/bookedos-go7.git main
git worktree add -b codex/adaptive-next ../bookedos-adaptive-next FETCH_HEAD
cd ../bookedos-adaptive-next
git cherry-pick -x 22e1c58 f651262 40da0eb 01df037
```

| Commit | What to keep |
| --- | --- |
| `22e1c58` | Native E-Ink Settings switch, bridge policy and controller replay from [PR #14](https://github.com/bookedos/bookedos-go7/pull/14) |
| `f651262` | Optional Quick Panel tile with the standard selected appearance |
| `40da0eb` | Quick Panel transition handling, rejection of stale display frames and regression tests |
| `01df037` | Check the live buffer before the flash and reject moving copies of the previous screen |

Check the target first. Omit any changes it already includes. Resolve conflicts against the new display rules or use `git cherry-pick --abort` to stop. Do not replay these commits on a branch that already contains them. The patch series was tested against upstream `ea49635`.

## Verify the update

Run the [Adaptive checks](ADAPTIVE.md#verification) and [build instructions](../BUILD.md). The existing host suite at `ea49635` had four failures in sleep and power-off deadlines. Compare with the new base before attributing a failure.

Use a matching system build for the Settings and display service pair. Turn on **E-Ink Settings → Device → Refresh → Adaptive**. To add the optional button, open **Quick Panel → Edit → Add → Adaptive**. It uses the same saved switch. Check that turning it off restores the previous profile and leaves app rules alone.

On hardware, inspect both opening and closing the Quick Panel. After a black pulse, the old screen should never return. Check partial corrections, delayed flashes, the Home swipe, pen, manual clean, wake and reboot. The [benchmark](https://github.com/bookedos/bookedos-go7/pull/15) measured controller requests on the initial branch. Repeat it for each new release before comparing timings. A matching request count alone cannot establish what the panel displayed.
