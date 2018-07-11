## Форматы выдачи разбора tshark.
ek|fields|json|pdml|ps|psml|text

### Пример выдачи

tshark -i eth0 -T json

```json
  {
    "_index": "packets-2018-07-11",
    "_type": "pcap_file",
    "_score": null,
    "_source": {
      "layers": {
        "frame": {
          "frame.interface_id": "0",
          "frame.encap_type": "1",
          "frame.time": "Jul 11, 2018 23:50:45.345259219 MSK",
          "frame.offset_shift": "0.000000000",
          "frame.time_epoch": "1531342245.345259219",
          "frame.time_delta": "1.335116333",
          "frame.time_delta_displayed": "1.335116333",
          "frame.time_relative": "2.303999580",
          "frame.number": "7",
          "frame.len": "66",
          "frame.cap_len": "66",
          "frame.marked": "0",
          "frame.ignored": "0",
          "frame.protocols": "eth:ethertype:ip:tcp"
        },
        "eth": {
          "eth.dst": "94:4a:0c:dc:80:d2",
          "eth.dst_tree": {
            "eth.dst_resolved": "Sercomm_dc:80:d2",
            "eth.addr": "94:4a:0c:dc:80:d2",
            "eth.addr_resolved": "Sercomm_dc:80:d2",
            "eth.lg": "0",
            "eth.ig": "0"
          },
          "eth.src": "08:11:96:09:b2:90",
          "eth.src_tree": {
            "eth.src_resolved": "IntelCor_09:b2:90",
            "eth.addr": "08:11:96:09:b2:90",
            "eth.addr_resolved": "IntelCor_09:b2:90",
            "eth.lg": "0",
            "eth.ig": "0"
          },
          "eth.type": "0x00000800"
        },
        "ip": {
          "ip.version": "4",
          "ip.hdr_len": "20",
          "ip.dsfield": "0x00000000",
          "ip.dsfield_tree": {
            "ip.dsfield.dscp": "0",
            "ip.dsfield.ecn": "0"
          },
          "ip.len": "52",
          "ip.id": "0x0000b9cf",
          "ip.flags": "0x00000002",
          "ip.flags_tree": {
            "ip.flags.rb": "0",
            "ip.flags.df": "1",
            "ip.flags.mf": "0"
          },
          "ip.frag_offset": "0",
          "ip.ttl": "64",
          "ip.proto": "6",
          "ip.checksum": "0x000057bf",
          "ip.checksum.status": "2",
          "ip.src": "192.168.1.71",
          "ip.addr": "192.168.1.71",
          "ip.src_host": "192.168.1.71",
          "ip.host": "192.168.1.71",
          "ip.dst": "13.33.90.37",
          "ip.addr": "13.33.90.37",
          "ip.dst_host": "13.33.90.37",
          "ip.host": "13.33.90.37",
          "Source GeoIP: Unknown": "",
          "Destination GeoIP: United States, Seattle, WA, 47.634399, -122.342201": {
            "ip.geoip.dst_country": "United States",
            "ip.geoip.country": "United States",
            "ip.geoip.dst_city": "Seattle, WA",
            "ip.geoip.city": "Seattle, WA",
            "ip.geoip.dst_lat": "47.634399",
            "ip.geoip.lat": "47.634399",
            "ip.geoip.dst_lon": "-122.342201",
            "ip.geoip.lon": "-122.342201"
          }
        },
        "tcp": {
          "tcp.srcport": "56774",
          "tcp.dstport": "443",
          "tcp.port": "56774",
          "tcp.port": "443",
          "tcp.stream": "3",
          "tcp.len": "0",
          "tcp.seq": "1",
          "tcp.ack": "1",
          "tcp.hdr_len": "32",
          "tcp.flags": "0x00000010",
          "tcp.flags_tree": {
            "tcp.flags.res": "0",
            "tcp.flags.ns": "0",
            "tcp.flags.cwr": "0",
            "tcp.flags.ecn": "0",
            "tcp.flags.urg": "0",
            "tcp.flags.ack": "1",
            "tcp.flags.push": "0",
            "tcp.flags.reset": "0",
            "tcp.flags.syn": "0",
            "tcp.flags.fin": "0",
            "tcp.flags.str": "\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7A\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7\u00c2\u00b7"
          },
          "tcp.window_size_value": "342",
          "tcp.window_size": "342",
          "tcp.window_size_scalefactor": "-1",
          "tcp.checksum": "0x00006c9f",
          "tcp.checksum.status": "2",
          "tcp.urgent_pointer": "0",
          "tcp.options": "01:01:08:0a:ff:ff:63:c0:6e:66:40:5a",
          "tcp.options_tree": {
            "No-Operation (NOP)": {
              "tcp.options.type": "1",
              "tcp.options.type_tree": {
                "tcp.options.type.copy": "0",
                "tcp.options.type.class": "0",
                "tcp.options.type.number": "1"
              }
            },
            "No-Operation (NOP)": {
              "tcp.options.type": "1",
              "tcp.options.type_tree": {
                "tcp.options.type.copy": "0",
                "tcp.options.type.class": "0",
                "tcp.options.type.number": "1"
              }
            },
            "Timestamps: TSval 4294927296, TSecr 1852194906": {
              "tcp.option_kind": "8",
              "tcp.option_len": "10",
              "tcp.options.timestamp.tsval": "4294927296",
              "tcp.options.timestamp.tsecr": "1852194906"
            }
          }
        }
      }
    }
  }

```