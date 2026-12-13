# Day 42 – Create a Custom Docker Bridge Network

## Objective
Create a custom Docker network named `official` on App Server 2 using the bridge driver.

## Requirements
- **Server:** App Server 2 (`stapp02`)
- **Network Name:** `official`
- **Driver:** `bridge`
- **Subnet:** `10.10.1.0/24`
- **IP Range:** `10.10.1.0/24`

## Implementation

### 1. Connect to App Server 2
```bash
ssh steve@stapp02
```

### 2. Create Docker Network
```bash
sudo docker network create \
  --driver bridge \
  --subnet 10.10.1.0/24 \
  --ip-range 10.10.1.0/24 \
  official
```

### 3. Verify Network
```bash
sudo docker network inspect official
```

### 4. List Docker Networks
```bash
sudo docker network ls
```

## Verified Configuration

| Parameter | Value |
|---|---|
| Network Name | official |
| Driver | bridge |
| Subnet | 10.10.1.0/24 |
| IP Range | 10.10.1.0/24 |

## Key Learnings

- Docker networks enable communication between containers.
- Bridge networks connect containers on the same Docker host.
- Subnets define network IP address ranges.
- IP ranges control the addresses Docker can assign.
- `docker network inspect` displays detailed network configuration.
- `docker network ls` lists available Docker networks.

## Screenshots

### Task Screenshot
![Day 42 Task](Picture/Screenshots/Day-42-Task.png)

### Solution Screenshot
![Day 42 Solution](Picture/Screenshots/Day-42-Solution.png)

## Outcome

Successfully created and verified the custom Docker bridge network `official` on App Server 2.

**Status: Completed**

