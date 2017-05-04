# Large Opaque resource
LWM2M supports resources that are opaque for large binary data such as firmwares and statistics, etc.

The lwm2m engine supports read out (Read) of large opaque data. This is implemented by having an option to
register an opaque stream callback:

```void lwm2m_engine_set_opaque_callback(lwm2m_context_t *ctx, lwm2m_write_opaque_callback cb)`

The idea with the callback is that the one producing the data will get a callback on each new CoAP
Block2 request that will indicate requested number of bytes to produce. The callback also needs to indicate
if there is more to send or not by setting  `WRITER_HAS_MORE in writer_flag`. When this is not signalled
the callback will be removed and no more callbacks will come.

The offset i context is starting from this specific resource so the first byte will be at offset 0 (and
that will be the first callback). The second block will be at whatever offset the block size is in combination
of the last number of produced data. (can be other the BLOCK2 size as something else might have been produces before this resource in the case of the TLV format).

      #define LEN 900
      static lwm2m_status_t
      opaque_callback(lwm2m_object_instance_t *object,
                      lwm2m_context_t *ctx, int num_to_write)
      {
        int i, pos;
        for(i = 0; i < num_to_write; i++) {
          ctx->outbuf[i + ctx->outlen] = '0' + (i & 31);
          if(i + ctx->offset == LEN) break;
        }
        ctx->outlen += i;
        /* indicate that there is more data if all data is not yet output */
        if(ctx->offset + i < LEN) {
          ctx->writer_flags |= WRITER_HAS_MORE;
        }
        return LWM2M_STATUS_OK;
      }



