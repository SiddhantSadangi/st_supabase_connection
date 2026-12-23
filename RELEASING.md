# Releasing st-supabase-connection

The release workflow uses PyPI Trusted Publishing. It does not need a PyPI username,
password, or long-lived API token.

Replace `X.Y.Z` in the examples with the value of `__version__` in
[`src/st_supabase_connection/__init__.py`](src/st_supabase_connection/__init__.py)
at the release commit. Use the bare version for pip and `vX.Y.Z` for the GitHub tag.

## One-time setup

1. Merge `.github/workflows/publish_PYPI_each_tag.yml` into the default branch.
2. In the GitHub repository settings, create environments named `testpypi` and `pypi`.
3. Require manual approval for the `pypi` environment. Restrict it to release tags such as
   `v*` if the repository's GitHub plan supports deployment tag restrictions.
4. On the existing PyPI project, open **Manage > Publishing** and add a GitHub Actions
   trusted publisher with these values:

   - Owner: `SiddhantSadangi`
   - Repository: `st_supabase_connection`
   - Workflow: `publish_PYPI_each_tag.yml`
   - Environment: `pypi`

5. Configure the same publisher on TestPyPI, using the `testpypi` environment. If the
   project does not exist there yet, create a pending publisher for
   `st-supabase-connection`.
6. Delete the obsolete `PYPI_USERNAME` and `PYPI_PASSWORD` GitHub secrets, if present,
   and revoke any superseded PyPI API tokens.

PyPI and TestPyPI accounts are separate. Both publishers must be configured before their
corresponding jobs can authenticate.

## Rehearse on TestPyPI

1. Open **Actions > Publish Python package > Run workflow** on the default branch.
2. The workflow runs all library and demo tests, builds and validates both distributions,
   and publishes only to TestPyPI.
3. In a clean virtual environment, start in an empty directory. Download the exact
   wheel from TestPyPI, then install it with dependencies from PyPI.

   ```bash
   python -m pip download --no-deps --only-binary=:all: \
     --index-url https://test.pypi.org/simple/ \
     "st-supabase-connection==X.Y.Z"
   python -m pip install --index-url https://pypi.org/simple/ ./st_supabase_connection-*.whl
   python -m pip check
   ```

TestPyPI does not allow replacing an uploaded file. If you need to upload a new
build of a version already on TestPyPI, bump `__version__` before rerunning the workflow.

## Publish to PyPI

Before publishing, run a brief browser smoke test against the updated demo:

- Sign in, read Database and Storage results, sign out, and return to both workspaces:
  previous results and downloads must be gone. Repeat with a different account.
- Review a write, check that an incorrect phrase cannot confirm it, then cancel.
  Confirm only against a disposable test target; verify the result and clean up.
- Confirm fresh reads are the default and cached reads can be enabled explicitly.
- Check sidebar navigation and the version display at desktop and narrow window widths.

AppTest covers server-side state transitions but is not a substitute for checking
the actual dialog lifecycle and layout in a browser.

1. Confirm CI passes on the release commit.
2. Confirm `__version__` matches the intended release version.
3. Create and publish a GitHub Release for that commit with the tag `vX.Y.Z`.
4. Approve the `pypi` environment deployment after reviewing the build job.
5. Verify the release on PyPI in a fresh virtual environment.

   ```bash
   python -m pip install --index-url https://pypi.org/simple/ "st-supabase-connection==X.Y.Z"
   python -m pip check
   ```

The workflow accepts both `vX.Y.Z` and `X.Y.Z`. Before uploading to PyPI, it strips
an optional leading `v` and checks that the result matches `__version__` exactly.
