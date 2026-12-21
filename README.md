# SYNRAX Project Starter

Start a SYNRAX project with a name, a plan and a list of files to share.
This blueprint includes no sample data and requires no tools, plugins or
runtimes. Importing it starts no jobs.

## Make it yours

1. On GitHub, select **Use this template → Create a new repository**.
   Choose who can read your copy. Clone it to your computer.
2. Edit [synrax.yaml](synrax.yaml). Replace `org.example.project-starter`
   with a unique ID such as `org.example.inventory` and set `name` to
   the title people should see. Keep the ID for future updates.
3. Fill in the [project guide](docs/guide.md). Replace this introduction
   with a short description of what someone can do with your project.
4. Add the files you want to share to `files` in `synrax.yaml`. Remove
   entries for any files you delete. Review the full Git commit for
   secrets and private data, including files outside the package.

## Where things go

| Folder | What to put there |
| --- | --- |
| [docs](docs/guide.md) | Purpose, setup, permissions and acceptance checks |
| [assets](assets/README.md) | Reusable resources and credits |
| [data](data/README.md) | Input descriptions and small, safe examples |
| [workflows](workflows/README.md) | Steps, decisions and approvals |
| [outputs](outputs/README.md) | Expected results and how to check them |

Add only the dependencies you need. `requirements.tools` lists Workbench
tool keys, `datasets` lists SHA-256 content IDs and `runtimes` lists runtime
IDs. `plugins` holds exact plugin releases. These entries let Workbench
check what is available before import. They do not install software.

## Build and check a package

Use a SYNRAX source checkout with its Python dependencies installed. From
that checkout, point `project` at your copy. Choose a new archive path
for each build. Keep the archive outside your project folder.

```sh
project=../my-project
archive=../my-project-1.0.0.synrax
python3 -m sdk.package build "$project" --out "$archive"
python3 -m sdk.package inspect "$archive"
unzip -o "$archive" synrax.lock checksums.sha256 -d "$project"
python3 -m sdk.package inspect "$project"
```

Check that both inspections show `"ready": true` and the same `digest`.
Commit the generated `synrax.lock` and `checksums.sha256` with the manifest
and listed files. For each update, increase `version` and repeat these steps.

## Open in Workbench

Choose **Projects → Import project → .synrax file**. Select the archive,
choose **Check project**, and review the files and requirements before
confirming. Use this method for private repositories. The Git URL option
accepts public repositories only.

## License

The starter is licensed under [Apache-2.0](LICENSE). Document the terms
for material you add and check that you have permission to share it.
