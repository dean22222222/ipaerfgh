SOUND BOARD - BUILD THE .IPA ONLINE (no Xcode needed)

1. github.com > free account > New repository. Make it PUBLIC (iPhone builds are free for public repos).
2. Upload everything in this folder: Sources, project.yml, README.txt.
3. THE HIDDEN FOLDER: GitHub's uploader often skips ".github". So also do:
   Add file > Create new file > in the name box type:  .github/workflows/ios.yml
   (typing the slashes makes the folders) > paste in ALL of workflow-ios.yml.txt > Commit.
4. Click the Actions tab. Wait ~5 minutes for a green check.
5. Click the finished run > scroll to the bottom > Artifacts > SoundBoard-ipa > download > unzip.
6. SoundBoard.ipa is unsigned. Sign and install it with Sideloadly (sideloadly.io) and your Apple ID.
