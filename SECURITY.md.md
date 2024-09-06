We use a `SECURITY.md` with some constraints, it should contain a table with the column:

- `Version` the name of the version, should match with the branch name.
- `Alternate Tag` an optional column that used when we publish a docker image to publish it on more than one tag, it is a tag on this column is also present in the `Version` it's to give an and of support date of the moving tag.
- `Supported Until` the end of support date, can also be:
  - `To be defined` used when we want to set the end of support related to another project, that's not released yet.
  - `Best effort` used when the support is ended, but we continue to apply the CVE, but the support can end from one day to the next.
  - `Uncupported` used when there is no more support, security scan on this version.

Some additional column can be added, and the order is not relevant.

This is needed because we use the information from this file in some tools like the publishing and the auditing.

From version `1.6.19` you can use `c2cciutils-security-md` to check your file.

Simple example:
```md
# Security Policy

## Supported Versions

| Version | Supported Until |
| ------- | --------------- |
| <= 1.13 | Unsupported     |
| 1.15    | Best effort     |
| 1.16    | 23/06/2025      |
| 1.17    | To be defined   |
```

Example with alias:
```md
# Security Policy

## Supported Versions

| Version         | Supported Until | Alternate Tag |
| --------------- | --------------- | ------------- |
| 7.6             | 23/06/2025      |               |
| 7.6-gdal3.7     | Best effort     |               |
| 7.6-gdal3.8     | Best effort     | 7.6           | 
| 7.6-gdal3.9     | Best effort     |               | 
```

The 7.6 line is here only to provide Supported Until date.

The branch `7.6-gdal3.7` will be published on the tab `7.6-gdal3.7`.

The branch `7.6-gdal3.8` will be published on the tab `7.6-gdal3.8`, and `7.6` because of the value in the `Alternate Tag`.

The branch `7.6-gdal3.9` will be published on the tab `7.6-gdal3.9`, and `latest` because he is on the last line, and latest is not on other `Alternate Tag`.