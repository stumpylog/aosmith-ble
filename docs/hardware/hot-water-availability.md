# Hot water availability

Block 27 param 23 behaves like a hot water availability level (**partly verified on hardware**: seen falling with a draw and rising through the reheat; the value names are third-party).

On the HPTS-50:

- It read 5 after morning showers and rose to 10 partway through the reheat, while the compressor was still running. It stayed 10 when the compressor stopped.
- It stayed 10 through a hot tap draw big enough to start the compressor, so it changes in coarse steps.

On the HPTS-66 (firmware 6.0, HYBRID), polled about once a minute through a bathtub fill of about 11 minutes:

- The compressor started about a minute after the draw began.
- The field read 10 for a minute, then 5, then 0 about 8 minutes into the draw.
- It held 0 for about 5.5 hours while the compressor ran alone (power 356 W throughout; energy averaged about 350 W, so no element ran).
- It rose to 5, then to 10 about 40 minutes later, and the compressor stopped about 30 minutes after that. The whole reheat took 6 hours 48 minutes.

Over several days of polling the HPTS-66 also showed:

- The field drops after the usual morning and evening draws, and climbs back while the compressor runs.
- Near a boundary it can alternate between two adjacent values every minute or two for 10 to 25 minutes before settling.
- Once, the first read after a reconnect returned 0 with the compressor idle and no known draw (**unexplained**). It followed a period when the heater had stopped advertising and its Bluetooth light was off, until a press of the Bluetooth button.

A third-party report names the values 0, 5 and 10 Low, Medium and High (**from a third-party report**). See [Blocks](../protocol/blocks.md#block-27).

The official app issues only two read commands over BLE in every capture: Block 11 params 0-15 and Block 2 param 7. It never reads this field, so the app's own hot water availability screen probably comes from somewhere else, for example the cloud (**unverified**).

`HOT_WATER_PLUS_LEVEL` is a mode overlay setting, not a gauge ([reference](../protocol/reference.md)).

Tank temperature is not exposed over BLE, as far as any evidence shows: no block dumped from the test unit holds a plausible tank temperature, and no manual mentions one being reported. Related open leads are tracked in [open questions](../research/open-questions.md).
