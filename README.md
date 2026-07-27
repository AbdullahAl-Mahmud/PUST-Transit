# Fix Vercel 404 for PUST Transit

A deployment that finishes in about one second and displays Vercel `404: NOT_FOUND` did not run the Flutter build or did not use the directory containing this project.

## Repository structure

The selected Vercel Root Directory must directly contain:

- `pubspec.yaml`
- `package.json`
- `vercel.json`
- `vercel_build.sh`
- `lib/`
- `web/`

If GitHub shows these files inside a folder named `pust_transit_demo_vercel_fixed`, select that folder as the Vercel Root Directory. If these files are visible immediately at the repository root, leave Root Directory blank.

## Vercel settings

Open the Vercel project and go to **Settings -> Build and Deployment**.

Set:

- Framework Preset: `Other`
- Root Directory: blank when the Flutter files are at repository root; otherwise select the exact folder containing `pubspec.yaml`
- Build Command: `npm run build`
- Output Directory: `build/web`
- Install Command: `echo "No Node packages to install"`

Then open **Deployments**, choose the latest deployment menu, and select **Redeploy**. Disable the build cache for the first corrected redeployment.

## Successful build log

The log should include lines similar to:

```text
Installing Flutter (stable)...
Flutter version:
Running "flutter pub get"...
Building lib/main.dart for the Web...
Flutter web output created successfully:
index.html
flutter_bootstrap.js
main.dart.js
```

If the deployment still takes about one second, the Root Directory is still wrong or the Build Command override is blank.
