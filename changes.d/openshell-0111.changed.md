- Built against OpenShell 0.1.11, where it was 0.1.10: the driver's
  crates come from that release, the package requires its
  `openshell-supervisor` and `openshell-sandbox`, and the tests run its
  gateway. Run it with an OpenShell gateway of 0.1.11. The driver's
  protocol with the gateway is unchanged; it stays an external driver
  on `socket_path`, so the gateway's new `driver_dir` does not apply.
- Building the driver needs Rust 1.95, where it was 1.94, as OpenShell
  0.1.11 does.
