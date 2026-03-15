# Distributed Leaderboard System

## Description
This project implements a distributed leaderboard system using TCP socket programming in Python.  
Multiple clients can connect to a server and update scores. The server maintains a real-time leaderboard.

## Features
- TCP socket communication
- Multi-client support
- Real-time leaderboard updates
- Multi-threaded server

## Architecture
Client-Server Architecture

Clients send score updates to the server.  
The server stores scores and sends the updated leaderboard to clients.

## How to Run

Start server:
py server.py

Run client:
py client.py

Enter player name and score.

## Example Output

Leaderboard:
[('Rahul', 200), ('Sai', 100)]
