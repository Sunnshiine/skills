# Clean simulator baselines

A new simulator does its first-boot work again after every lease. A copy of a saved baseline has already done it, so it boots for about half the CPU. Agents use a baseline when its name starts with `clean-` (see `config/global-instructions.md`).

Make one per model on each Mac that runs Simlock:

```shell
simlock lease --platform ios --device "iPhone 17 Pro" --detach --ttl 15m
# Install nothing and open nothing. Wait two minutes for the first-boot work to finish.
simlock baseline save clean-iphone-17-pro --lease <lease id>
```

Saving ends the lease. The copy takes about 3.4 GB on disk.

Make it again after an iOS runtime update or a change to Simlock's slim categories. To stop using it, run `simlock baseline remove clean-iphone-17-pro --yes`. Agents then get new simulators again.
