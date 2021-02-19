## Constraints

* Support for macOS and Windows Home, (and Linux)
* runs on dual-core i5 processor with 8GB of RAM (or Apple M1)
* all open source software, except for the OS itself
* long-running host that keeps images and apps across reboots

We have (at least) three implementation choices:

### Implement a k3s bootstrapper in upstream minikube

#### Advantages

* Provides a unified cross-platform API to manage k3s clusters.  Less
  platform-specific code in the application.

* *Maybe* upstream will provide an implementation to run k3s on Apple M1.
  Timeframe is uncertain, but we can contribute to speed it up.

* We get support for other hypervisors "for free" in case we ever want to
  support anything besides hyperkit (e.g. if we want to support libvirt on
  Linux).

* Provides easy k3s dev setup on "all" minikube targets, using different drivers
  (for commandline users not using the GUI app).

* Shows cooperation between SUSE and upstream community.

#### Disadvantages

* Assumes upstream is going to accept changes.

* A lot of work to implement properly.

* Changes for long-running VMs (change CPU/memory/disk without losing the
  installed apps/images) requires changes to the libmachine API, which requires
  minikube to fork libmachine.

* We will need a custom "wsl2" driver for Windows to avoid configuring openssh
  in the target "distro" (the "ssh" driver also currently doesn't work on
  Windows).

### Use minikube with proof-of-concept k3s support

We have a proof-of-concept implementation that supports a k3s bootstrapper for
the `minikube start` command. It is **not** fully implemented, e.g. most
configuration options are not passed through, doesn't support multi-node
clusters etc.

We should rename this fork to avoid confusion, if we want to keep using the
prototype, even though it isn't exposed to the users at all.

#### Advantages

* We already have a prototype; on macOS the GUI app already works with the
  "hyperkit" driver.

* On Windows this *should* work with the "ssh" driver, but doesn't so far
  because of issues with the driver. Ideally we would want a WSDL2 driver so
  that we don't need SSH inside the distro.

* On Linux this should work with the "none" driver, but has not been tested.

* We can fork libmachine and change it however we need to; maybe use
  rancher-machine and get changes implemented there.

* *Probably* can still leverage the upcoming M1 support from upstream.

#### Disadvantages

* Most of the "upstream minikube support for k3s" disadvantages apply here too,
  except that we can cut corners by not implementing features we don't intend to
  use in the app.

* Still work remaining to implement missing functionality (e.g. network
  configuration).

* Hard to maintain. Need to understand minikube codebase to make changes. Wasted
  effort to map to an abstraction made for kubeadm. We have to maintain the k3s
  bootstrapper model without getting the benefit of it being available upstream.

* Still have to fork/modify libmachine to implement the changes we want.

### Write our own hyperkit driver wrapper

k3s provides most of the bootstrap functionality internally, so we only need
minimal VM management capabilities:

* on macOS we just want to use hyperkit
* on Windows we can create and run on our own WSL2 "distro"
* on Linux we can run k3s natively

#### Advantages

* We really only need to implement a CLI wrapper for the hyperkit machine
  driver; we don't need to go through the libmachine API.

* Most likely significantly smaller binary; minikube is larger than k3s
  itself. Not sure if this is significant though.

* Full control over the implementation; no need to compromise with conflicting
  design goals.

#### Disadvantages

* Downloading and caching of k3s binaries and filesystem tarballs has to move to
  the application layer.

* The logic for managing machines is different between platforms and will have
  to move to the application layer because we no longer use libmachine.

* Support for Apple M1 architecture unknown, but we could probably still
  cooperate, or at least exchange ideas with the minikube project.

* There may be additional work involved to manage networking between the VM and
  the host; it is unclear how much of the minikube support would benefit us
  given that we already manage port forwarding etc in the app itself.

#### Maybe we can drop the driver completely?

Maybe the functionality of the hyperkit is simple enough that we don't need
a wrapper, but can implement the whole functionality inside the app itself.
In the end it is just running the `hyperkit` background process to start the
VM, and has some logic to find and terminate running VMs.

### Use our own wrapper around libmachine

Similar to writing our own hyperkit driver, just one layer up in the API stack.

#### Advantages

* Would allow us to use other libmachine drivers as well.

#### Disadvantages

Same as the hyperkit driver wrapper, plus:

* We would still need to fork libmachine and extend the API to implement
  our desired extensions.

## Recommendation

I personally like the idea of managing dev setups of k3s with minikube.

However, I'm unconvinced of the value in general. It would require more effort,
acceptance from upstream, and very likely longer development timelines.

So unless SUSE explicitly assigns significant value to k3s support in minikube,
and the collaboration with upstream, I would instead recommend to build just the
minimal hyperkit driver controller and move the rest of the logic into the
application itself.

I strongly recommend **against** using the prototype for the final application,
mostly because of maintenance concerns.
