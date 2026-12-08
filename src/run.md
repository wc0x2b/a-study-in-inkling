# Run it yourself

These steps run the `squashfs_v2` task with the config of this book. They
need Linux or macOS, git, a Rust toolchain and an
[OpenRouter](https://openrouter.ai) API key.

1. Install maki 0.7.4. The bench used the release binary of this version.

   ```sh
   curl -fsSL https://maki.sh/install.sh | sh -s v0.7.4
   ```

2. Make a directory for the run, and put the three files of
   [Config files](files.md) in `config/maki/`. The run reads its config from
   this directory, so your own maki config does not change the result.

   ```sh
   mkdir -p ~/inkling-run/config/maki ~/inkling-run/state
   cd ~/inkling-run
   export XDG_CONFIG_HOME=$PWD/config XDG_STATE_HOME=$PWD/state
   unset MAKI_PROFILE
   export OPENROUTER_API_KEY=<your key>
   ```

3. Start `maki` one time in this shell, and approve the maki-local-models
   package. Then quit maki.

4. Clone backhand at the commit that the bench used.

   ```sh
   git clone https://github.com/wcampbell0x2a/backhand squashfs_v2
   git -C squashfs_v2 checkout 2de4081
   ```

5. Save the prompt of [The bench prompt](prompt.md) as `prompt.txt` in
   `~/inkling-run`. Then run maki in the clone, in the same shell:

   ```sh
   cd squashfs_v2
   timeout 4h maki -p --yolo -m openrouter-128k/thinkingmachines/inkling-2-mini \
     "$(cat ../prompt.txt)"
   ```

6. Run the two commands at the end of the prompt. Then make sure that the
   tests in `backhand-test/tests/v2.rs` read each of the four images and check
   each file, as the prompt tells. The bench also ran 6 tests of its own, which
   this book does not give.

`--yolo` lets maki run each command with no approval. Run it in a container or
a virtual machine if the model must not get access to your files. On macOS,
install coreutils and use `gtimeout` in place of `timeout`.

## Differences from the bench runs

- The G5OLS runs used an older `session_notes`. See [Plugins](plugins.md).
- The bench put the 4 test images in the hidden tests. The model downloads
  them itself, from the links in the prompt.
