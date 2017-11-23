
Message flow:
1. client -> server : JoinMessage
2. server -> client : JoinAckMessage(int id, bool joined)
3. client -> server : RequestStartMessage
4. server -> client : InitMessage(list of diskStates)
5. client -> server : InitAckMessage                       (ready)
6. server -> client : GameStateMessage(Playstate)
7. ...
8. updates
n. server -> client : GameStateMessage(END)