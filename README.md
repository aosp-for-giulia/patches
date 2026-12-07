# Lunaris patches

The OnePlus SM8650 device tree checks the `libperfmgr` branch of this repository
each time Android envsetup is sourced. Push the updated bundle to that branch
to publish it. No device tree update is needed.

Place numbered Git format-patch files under their Android checkout paths.
List paths in `projects` to specify application order. The script processes
unlisted patch directories afterward. It applies missing patches in filename
order within each project and rolls back that project's batch on conflict.

Keep the original commit hash in each patch's mail header and omit message
identifiers. Removing a patch from the bundle does not revert it in existing
checkouts.

If the fetch fails, envsetup warns and uses the last cached checkout when
available. The first run requires access to this repository.
