1.3.0 - Deployed 2018-09-28
* New grid has support for grouping on dimension tags.
* New grid has support for reference data.
* Fixed a bug that prevented changes made to be visible after removing a filter.
* Fixed a bug so that comments are visable after switching between tabs.
* Drop down box to add/move/remove dim values in apps is now unavailable if user doesn't own the app or the process is locked.
* Scrollbar in applists in admin GUI sometimes disappeared, this is now fixed.
* Update performance is increased when pasting a range of total cells.
* A couple of bugs that in some cases could result in duplicate rows in plan data have been fixed.
* Fixed a bug that prevented cache to be cleared in some cases, which might have resulted in the user experiencing inconsistency between different views in the system.
* Configuration cases for add/remove/move dim value compontents have been expanded and now handle several more variations of DepentendDimensions, ExcludeOnExistingValueType, LimitOnExistingValueType and IgnoreAccess.

1.2.1 - Deployed 2018-09-19
* Fixed a bug that prevented reference data to be shown for underlying users.
* Refresh button is always available, to update the data in the current view.
* Fixed a bug in access administration, where "Target all apps" option.
* Fixed a bug where some grid configurations with dimension tags prevented updates.
* Fixed a bug with search in app filters.
* Fixed a bug where apply button was enabled even when no changes had been made.
* Improved transaction handling to prevent some cases where duplicate lines could be created in a valuetype. 