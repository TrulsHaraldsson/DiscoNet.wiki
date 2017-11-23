
Message flow:
1. client -> server : JoinMessage
2. server -> client : JoinAckMessage(int id, bool joined)
3. server -> client : InitMessage(list of diskStates)
4. client -> server : InitAckMessage                       (ready)
5. server -> client : GameStateMessage(Playstate)
6. ...
updates
n. server -> client : GameStateMessage(END)