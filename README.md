```text
                             StarLet and NaPi Teams collaboration present

$$\      $$\ $$$$$$$\  $$\   $$\  $$$$$$\   $$$$$$\  $$\      $$\      $$$$$$$$\  $$$$$$\  $$$$$$$\
$$$\    $$$ |$$  __$$\ $$ |  $$ |$$  __$$\ $$  __$$\ $$ | $\  $$ |     \__$$  __|$$  __$$\ $$  __$$\
$$$$\  $$$$ |$$ |  $$ |$$ |  $$ |$$ /  \__|$$ /  \__|$$ |$$$\ $$ |        $$ |   \__/  $$ |$$ |  $$ |
$$\$$\$$ $$ |$$$$$$$\ |$$ |  $$ |\$$$$$$\  $$ |$$$$\ $$ $$ $$\$$ |$$$$$$\ $$ |    $$$$$$  |$$$$$$$  |
$$ \$$$  $$ |$$  __$$\ $$ |  $$ | \____$$\ $$ |\_$$ |$$$$  _$$$$ |\______|$$ |   $$  ____/ $$  __$$<
$$ |\$  /$$ |$$ |  $$ |$$ |  $$ |$$\   $$ |$$ |  $$ |$$$  / \$$$ |        $$ |   $$ |      $$ |  $$ |
$$ | \_/ $$ |$$$$$$$  |\$$$$$$  |\$$$$$$  |\$$$$$$  |$$  /   \$$ |        $$ |   $$$$$$$$\ $$ |  $$ |
\__|     \__|\_______/  \______/  \______/  \______/ \__/     \__|        \__|   \________|\__|  \__|
```

# MODBUS TCP to RTU gateway

[![ci](https://github.com/napilab/mbus-gw-t2r/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/napilab/mbus-gw-t2r/actions/workflows/ci.yml)

*[Русская версия: README_RU.md](README_RU.md)*

A yet another gateway for MODBUS TCP to RTU (Limited Edition especialy for LAB240 and NaPiLab Teams)

###	NaPi World
This project is developed and maintained by the NaPi Lab team
and is primarily tested on NaPi industrial single-board computers based on Rockchip SoCs.

####	NaPi Boards
If you are looking for a reliable hardware platform to run MODBUS transport sowftware in production,
check out the NaPi board lineup:

Welcome to NaPi Wolrd (https://github.com/napilab/napi-boards) for more information!

Right now is available:

- NAPI2 — RK3568J, RS-485 onboard, Armbian
- NAPI-C — RK3308, compact, industrial grade


###	Introduction
A easy-to-use TCP-to-RTU gateway for MODBUS protocol is supposed to be used as a tutorial (and not only) for:

 - a development of general programming skills
 - a programming skill esspecialy for I/O on  RS323 and RS-485 ports
 - basic checking of work of MODBUS-capable devices
 - build two-directionional gateways for TCP-to-RTU and RTU-to-TCP (not implemented yet)
 - transparently pass serial I/O over TCP (available: the RAW listener mode), and a console server for Cisco or VAX consoles with BREAK (the TELNET mode)

###	Main features & advantages
  - serves multiple MODBUS-capable devices on single RS-485 line
  - serves single RS-485 line on multiple TCP-ports
  - support of RS-232 and RS-485 specific signaling
  - single process with multithreaded architecture for high performance
  - coordinating access between multiple TCP-clients is connected to single serial bus\device
  - robust error handling and recognizing of serial-line garbage and trouble-recovery tecnicks

###	When to choose mbusgw-t2r over mbusd

This project is an alternative to the well-known [mbusd](https://github.com/3cky/mbusd)
gateway --- for the case when a high efficiency at a lower resource consumption is the
point. Both translate MODBUS TCP to RTU; the differences which matter in practice:

  - **The serial line discipline.** The end-of-frame is detected by the honest t3.5 silence
    criteria with the specification-mandated inter-frame gap --- the RTU bus is driven at its
    physical maximum, no fixed per-request pauses are inserted.
  - **The waiting model.** All the waiting is `poll()`-driven with no timers ticking in the
    background: an idle gateway consumes practically zero CPU, which matters on a small
    industrial SBC running from a modest power budget.
  - **The diagnostics.** Every error is a coded, greppable log message with the concrete
    reason (the CRC values, the `errno`, the allowed range) --- the troubleshooting is a
    reading exercise, not a guessing one.
  - **The extras.** Several TCP ports per one line, several lines per one process, the
    built-in Time Stamp pseudo device, the RS-485 kernel direction control --- all in a
    ~100 KB binary that needs nothing beyond libc.

If mbusd already serves you well --- keep it. If you are squeezing the most out of a busy
RS-485 line on a small box, or you are tired of guessing why a request failed --- this
gateway is for you.

###	Reliability, footprint & performance

**No error slips through.** Every RTU frame coming from the line is validated before it is
believed: the CRC16 trailer is verified, the frame length is checked against the sane
[5..256] octets range, the end-of-frame is detected by the honest t3.5 silence criteria of
the MODBUS over Serial Line specification, and the answer is matched against the request by
the slave address and the function code. Wire-declared lengths are never trusted. Line
garbage --- even hundreds of octets of it --- is rejected with a clean MODBUS exception to
the TCP client, the line is flushed, and the very next request is served normally.

**No error is silent.** Every rejection produces a coded log message (`%T2R-E-CRC16ERR`,
`%T2R-E-NOANSWER`, ...) which na