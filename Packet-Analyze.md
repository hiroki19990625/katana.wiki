# Packet Analyze (1.13)
## LOGIN_PACKET
* BInt
* UVarInt - StringLen
* ByteArray - StringBody

## PLAY_STATUS_PACKET
* BInt

## SERVER_TO_CLIENT_HANDSHAKE_PACKET 
* UVarInt - StringLen
* ByteArray - StringBody

## CLIENT_TO_SERVER_HANDSHAKE_PACKET 
* No Payload

## DISCONNECT_PACKET 
* Byte
* UVarInt - StringLen
* ByteArray - StringBody

## RESOURCE_PACKS_INFO_PACKET 
* Byte
* Byte
* Short - Length
{
TODO
}
* Short - Length
{
TODO
}

## RESOURCE_PACK_STACK_PACKET 
* Byte
* UVarInt - Length
{
TODO
}
* UVarInt - Length
{
TODO
}
* Byte
* UVarInt - StringLen
* ByteArray - StringBody

## RESOURCE_PACK_CLIENT_RESPONSE_PACKET 
* Byte
* Short - Length
{
TODO
}

## TEXT_PACKET 
* Byte
* Byte
* if (0 || 5 || 6 || 9)
* UVarInt - StringLength
* ByteArray - StringBody
* endif
* if (1 || 7 || 8)
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody
* endif
* if (2 || 3 || 4)
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - Length
{
* UVarInt - StringLength
* ByteArray - StringBody
}
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody
* endif

## SET_TIME_PACKET 
* UVarInt

## START_GAME_PACKET 
* TODO

## ADD_PLAYER_PACKET 
* UVarLong
* UVarLong
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte - X?
* 4Byte - Y?
* 4Byte - Z?
* 4Byte - MX?
* 4Byte - MY?
* 4Byte - MZ?
* 4Byte - Yaw?
* 4Byte - Pitch?
* 4Byte - ?
* UVarInt - Length
{
TODO
}
* Meta?
* DataItem?
* UVarInt - Length
{
TODO
}

## TODO_ANALYZE..

## TICK_SYNC_PACKET
* 8Byte
* 8Byte

## TODO_ANALYZE..

## GUI_DATA_PICK_ITEM_PACKET *
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte

## SET_PLAYER_GAME_TYPE_PACKET 
* UVarInt

## SPAWN_EXPERIENCE_ORB_PACKET *
* 4Byte
* 4Byte
* 4Byte
* UVarInt

## CAMERA_PACKET *
* UVarLong
* UVarLong

## BOSS_EVENT_PACKET *
* UVarLong
* UVarInt
* if (0)
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte
* endif
* if (6)
* 2Byte
* endif
* if (7)
* UVarInt
* UVarInt
* endif
* if (1 || 3)
* UVarLong
* endif
* if (4)
* 4Byte
* endif
* if (5)
* UVarInt - StringLength
* ByteArray - StringBody
* endif

## COMMAND_BLOCK_UPDATE_PACKET *
* Byte
* if (0)
* UVarLong
* endif
* if (1)
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* Byte
* Byte
* endif
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody
* Byte
* 4Byte
* Byte

## COMMAND_OUTPUT_PACKET *
* UVarInt
* 8Byte
* 8Byte
* UVarInt - StringLength
* ByteArray - StringBody
* if (?)
* UVarLong
* endif
* Byte
* UVarInt
* UVarInt - Length
{
TODO
}
* UVarInt - StringLength
* ByteArray - StringBody

## ADD_BEHAVIOR_TREE_PACKET *
* UVarInt - StringLength
* ByteArray - StringBody

## RESOURCE_PACK_DATA_INFO_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte
* 4Byte
* 8Byte
* UVarInt - Length
* ByteArray - ByteBody
* Byte
* Byte

## RESOURCE_PACK_CHUNK_DATA_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte
* 8Byte
* UVarInt - StringLength
* ByteArray - StringBody

## RESOURCE_PACK_CHUNK_REQUEST_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* 4Byte

## SUB_CLIENT_LOGIN_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody

## NETWORK_STACK_LATENCY_PACKET 
* 8Byte
* Byte

## SCRIPT_CUSTOM_EVENT_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - StringLength
* ByteArray - StringBody

## CLIENT_CACHE_STATUS_PACKET 
* Byte

## ON_SCREEN_TEXTURE_ANIMATION_PACKET 
* 4Byte

## MAP_CREATE_LOCKED_COPY_PACKET
* UVarLong
* UVarLong

## STRUCTURE_BLOCK_UPDATE_PACKET 
* UVarInt
* UVarInt
* UVarInt
* StructureSettings
* Byte

## STRUCTURE_TEMPLATE_DATA_EXPORT_REQUEST 
* UVarInt - StringLength
* ByteArray - StringBody
* Byte
* Byte
* or
* Byte
* CompoundTag
* Byte

## STRUCTURE_TEMPLATE_DATA_EXPORT_RESPONSE
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt
* UVarInt
* UVarInt
* StructureSettings
* Byte

## UPDATE_BLOCK_PROPERTIES 
* CompoundTag

## UPDATE_SOFT_ENUM_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* UVarInt - Length
{
Byte, ?
}

## UPDATE_BLOCK_PACKET
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt

# UPDATE_BLOCK_SYNCED_PACKET
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarLong
* UVarLong

## CLIENT_CACHE_BLOB_STATUS_PACKET 
* UVarInt - Length
* UVarInt - Length
{
8Byte
}
{
8Byte
}

## CLIENT_CACHE_MISS_RESPONSE_PACKET 
* TODO

## EDUCATION_SETTINGS_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* Byte

## EMOTE_PACKET 
* UVarLong
* UVarInt - StringLength
* ByteArray - StringBody
* Byte

## MULTIPLAYER_SETTINGS_PACKET 
* UVarInt

## SETTINGS_COMMAND_PACKET 
* UVarInt - StringLength
* ByteArray - StringBody
* Byte

## ANVIL_DAMAGE_PACKET 
* Byte
* UVarInt
* UVarInt
* UVarInt

## COMPLETED_USING_ITEM_PACKET 
* 2Byte
* 4Byte

## NETWORK_SETTINGS_PACKET 
* 2Byte

## PLAYER_AUTH_INPUT_PACKET 
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* UVarLong
* UVarInt
* UVarInt
* if (4?)
* 4Byte
* 4Byte
* 4Byte
* endif

## StructureSettings
* UVarInt - StringLength
* ByteArray - StringBody
* Byte
* Byte
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarInt
* UVarLong
* Byte
* Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
* 4Byte
