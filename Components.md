# main.py

### main()
This is the entry point of the program. Firstly, it checks command line arguments, loads up the configuration files and starts the main loop for sending and receiving mail, which are done on separate threads.

# server.py
### server_socket
Listen socket for receiving email, non-blocking.

### client_pool
List of connected clients, the server receives at most one byte from each every iteration of the main loop.

### init()
Initializes the server socket.

### accept()
Accepts new connections and adds them to the connection pool.

### receive()
Wrapper for client.recv_char() to handle blocking I/O, disconnects and command execution for every client in the connection pool.

# client.py

### SocketDisconnectException
Empty class for better recognition of exceptions raised when a socket disconnects.

### Client
Class representing a connected client.

| field | description |
|-------|-------------|
| socket | Standard socket representing the connection.
| address | Numerical address of the client.
| port | Port chosen by the client.
| buffer | Receive buffer.
| state | Internal state of the client.
| timeout | Unix time value that determines when the connection will be automatically terminated by the server.
| hostname | Clients are identified by a hostname with the HELO command, unused.
| envelope | Envelope built from the client's commands.

### recv_char(self)
Receives one ASCII character from the socket stream.

### recv_data(self)
Helper function to handle the DATA command.

### send(self, string: str)
Sends an ASCII-encoded string at once.

### reset_timeout(self)
Moves the timeout time by a configuration defined increment.

### __init__(self, socket: socket, address: str, port: int)
Initializes the Client structure with default values and values passed as arguments.

# envelope.py

### Envelope
Class representing an envelope in the process of inbound/outbound transmission.

| field | description |
|-------|-------------|
| reverse_path | Origin |
| forward_path | Target |
| data         | Contents |

### process(self)
Processes incoming email, either relaying it further or storing it on the local machine.

### store(self, user: str)
Stores the contents of the envelope to the user's mailbox.

### __init__(self)
Initializes the Client structure with default values.

# relay.py

### relay_queue
Queue of envelopes for relaying.

### relay_socket
Socket connecting to remote MTA's relaying email to them.

### lookup_mx(domain: str) -> str
Performs a DNS lookup for an MX record.

### check_reply(reply: str) -> bool
Checks reply for its reply code, positive returns true, negative false.


### relay()
Relay email in the relay queue indefinitely on a second thread.
Unlike receiving email, sending is done one at a time.

# config.py

| field | default value |
|-------|---------------|
| RELAY_PORT | 25 |
| LISTEN_ADDR | 127.0.0.1 |
| LISTEN_PORT | 25 |
| MAX_CLIENTS | 10 |
| CLIENT_TIMEOUT | 100 (in seconds) |
| HOSTNAME       | socket.gethostname() |
| USER_LIST      | empty dictionary |

### load(mail_conf: str, user_conf: str)
Loads the configuration files.

### parse_users(user_conf: str)
Parses and loads the user.conf file into a dictionary.

# command.py

### email_regex
Regex for checking valid email addresses, supports numerical addresses in the host part (after the @ symbol).

### exec_command(client: Client)
Identifies the command and passes it to the relevant function.

### helo(client: Client)
### mail(client: Client)
### rcpt(client: Client)
### data(client: Client)
### rset(client: Client)
### noop(client: Client)
### quit(client: Client)

# reply.py

### service_ready(client: Client)
### service_busy(client: Client)
### service_terminate(client: Client)
### action_success(client: Client)
### sequence_fail(client: Client)
### invalid_command(client: Client)
### start_input(client: Client)
### syntax_error(client: Client)

# log.py

### starting()
### listening()
### sending()
### outbound_fail()
### outbound_success()
### outbound_received()
### inbound_received()
### accepted()
### terminated()
### command_issued()
### timeout()

# state.py

### State
Enum for the internal state of a client during envelope transfer.

- UNIDENTIFIED
- IDENTIFIED
- DATA