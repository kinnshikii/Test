on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: unzip -o glass-launcher.zip && bash build.sh
      - run: gh release create "v${{ github.run_number }}" glass-launcher.apk --title "Glass Launcher" --notes "APK"
        env:
          GH_TOKEN: ${{ github.token }}
