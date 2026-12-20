---
icon: microchip
---

# Amazon EC2 with Auto Scaling and Load Balancing

**Amazon EC2 with Auto Scaling and Load Balancing**

**Main objective:** Understand how to build a highly available, scalable web application using Amazon EC2, Auto Scaling Groups (ASG), Application Load Balancers (ALB), and CloudWatch.

### **1. Core AWS concepts**

| Service                   | Purpose                                                     |
| ------------------------- | ----------------------------------------------------------- |
| Amazon EC2                | Provides virtual servers in AWS.                            |
| AMI                       | Template used to launch EC2 instances.                      |
| Launch Template           | Defines instance configuration for launching EC2 instances. |
| Auto Scaling Group        | Automatically maintains and adjusts EC2 instance capacity.  |
| Application Load Balancer | Distributes incoming HTTP/HTTPS traffic across targets.     |
| Target Group              | Groups backend instances receiving traffic.                 |
| CloudWatch                | Monitors metrics and triggers alarms.                       |
| Availability Zone         | Separate infrastructure location within an AWS Region.      |
| VPC                       | Isolated virtual network for AWS resources.                 |
| Security Group            | Controls inbound and outbound network traffic.              |

### **2. Amazon EC2**

Amazon Elastic Compute Cloud (EC2) provides scalable virtual machines in AWS.

**Important configuration parameters:**

* AMI – Operating system and machine image.
* Instance type – CPU, memory, and networking capacity.
* Key pair – Authentication for administrative access.
* VPC and subnet – Network placement.
* Security group – Firewall rules.
* Storage – EBS volumes attached to the instance.

**Practical example:** Deploy two EC2 web servers in separate Availability Zones to improve application availability.

### **3. Launch Templates**

A Launch Template stores the configuration required to launch EC2 instances.

It can define:

* AMI ID.
* Instance type.
* Key pair.
* Security groups.
* EBS storage.
* Network settings.
* User data scripts.
* IAM instance profile.

**Why use it?**

When Auto Scaling launches a new instance, it uses the Launch Template to maintain consistent configuration across instances.

### **4. Auto Scaling Groups (ASG)**

An Auto Scaling Group automatically manages EC2 instance capacity.

Its primary responsibilities are:

1. Maintain the desired number of EC2 instances.
2. Replace unhealthy instances.
3. Scale out when demand increases.
4. Scale in when demand decreases.
5. Distribute instances across Availability Zones.

**Capacity settings:**

| Setting          | Meaning                                       |
| ---------------- | --------------------------------------------- |
| Minimum capacity | Lowest number of instances allowed.           |
| Desired capacity | Number of instances ASG attempts to maintain. |
| Maximum capacity | Highest number of instances allowed.          |

Example:

* Minimum: 2
* Desired: 2
* Maximum: 4

The ASG starts with two instances and can increase capacity up to four.

### **5. Availability Zones and High Availability**

An Availability Zone (AZ) is an isolated location within an AWS Region.

For high availability:

* Deploy EC2 instances across multiple AZs.
* Configure the Auto Scaling Group to use multiple subnets.
* Configure the Load Balancer to use the same Availability Zones.
* Ensure each instance has the required security group rules.

**Example architecture:**

<figure><img src="../.gitbook/assets/Screenshot 2026-12-20 at 7.36.43 PM.png" alt=""><figcaption></figcaption></figure>

If an instance or Availability Zone becomes unavailable, the application can continue serving traffic through healthy instances in other zones.

### **6. Target Groups**

A Target Group defines the backend destinations to which a Load Balancer forwards requests.

In the video, the following configuration is used:

| Parameter             | Configuration |
| --------------------- | ------------- |
| Target Group Name     | tg1           |
| Target Type           | Instances     |
| Protocol              | HTTP          |
| Port                  | 80            |
| IP Address Type       | IPv4          |
| Health Check Protocol | HTTP          |
| Health Check Path     | `/`           |

#### **Health checks**

The Load Balancer periodically checks whether backend instances are operational.

For example:

```
Protocol: HTTP
Port: 80
Path: /
```

If an instance fails health checks, the Load Balancer stops routing normal traffic to that unhealthy target.

**Important:** A health check only confirms the configured endpoint responds as expected. It does not necessarily confirm that every application component is functioning correctly.

#### **Dynamic target registration**

The video demonstrates associating the Target Group with the Auto Scaling Group.

This is important because:

* New instances are automatically registered.
* Terminated instances are automatically deregistered.
* The administrator does not need to manually maintain the backend list.

Avoid manually adding fixed instances when the intention is to use dynamic Auto Scaling registration.

### **7. Application Load Balancer (ALB)**

An Application Load Balancer operates at Layer 7 of the OSI model.

It distributes HTTP/HTTPS traffic between backend targets.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-20 at 7.37.16 PM.png" alt=""><figcaption></figcaption></figure>



#### **Configuration demonstrated**

| Parameter         | Value                     |
| ----------------- | ------------------------- |
| Name              | alb1                      |
| Type              | Application Load Balancer |
| Scheme            | Internet-facing           |
| IP Address Type   | IPv4                      |
| Listener Protocol | HTTP                      |
| Listener Port     | 80                        |
| Forwarding Target | tg1                       |

#### **How traffic flows**

```
Internet User
     |
     v
Application Load Balancer
     |
     v
Listener: HTTP / Port 80
     |
     v
Target Group: tg1
     |
     +----------+
     |          |
     v          v
  EC2-01      EC2-02
  AZ-1A       AZ-1B
```

The ALB uses the health status of its registered targets to determine where traffic can be sent.

#### **Testing the Load Balancer**

Once the ALB becomes active:

1. Copy its DNS name.
2. Open the DNS name in a browser.
3. Verify that the website loads.
4. Refresh multiple times.
5. Observe requests reaching different backend instances.

The demonstration shows traffic being distributed across instances in different Availability Zones.

### **8. Auto Scaling and Load Balancer Integration**

This is one of the most important parts of the practical demonstration.

The integration process:

1. Create a Target Group.
2. Create an Application Load Balancer.
3. Configure its listener.
4. Forward listener traffic to the Target Group.
5. Open the Auto Scaling Group configuration.
6. Edit its Load Balancing settings.
7. Select Application, Network, or Gateway Load Balancer Target Groups.
8. Associate `tg1`.
9. Save the configuration.

After association, newly launched instances are automatically registered with the Target Group.

### **9. Dynamic Scaling Policies**

The video demonstrates configuring a Target Tracking Scaling Policy.

Initially, the Auto Scaling Group has:

| Setting          | Initial value |
| ---------------- | ------------- |
| Minimum capacity | 2             |
| Desired capacity | 2             |
| Maximum capacity | 2             |

The maximum capacity is increased to four to permit scaling.

The network configuration is also updated to include additional Availability Zones.

#### **Scaling policy configuration**

The demonstration uses:

| Parameter    | Configuration                |
| ------------ | ---------------------------- |
| Policy type  | Target Tracking              |
| Metric       | ALB Request Count Per Target |
| Target Group | tg1                          |
| Target value | 50 requests per target       |

The idea is to maintain the request count per target around the configured target value.

#### **Scale-out**

When the application receives more traffic than its configured target, Auto Scaling increases the number of EC2 instances.

#### **Scale-in**

When demand decreases, Auto Scaling can reduce the number of instances while respecting minimum capacity.

The demonstration shows slower scale-in behavior to avoid removing capacity too quickly after a temporary traffic spike.

### **10. Amazon CloudWatch Integration**

CloudWatch is AWS's monitoring and observability service.

When the Target Tracking Policy is created, CloudWatch automatically creates the associated scaling alarms.

The demonstration shows two alarms:

* High alarm – Triggers scale-out.
* Low alarm – Triggers scale-in.

The example uses the following thresholds:

| Alarm | Condition                         | Evaluation                       |
| ----- | --------------------------------- | -------------------------------- |
| High  | Request count per target above 50 | 3 data points within 3 minutes   |
| Low   | Request count per target below 45 | 15 data points within 15 minutes |

These are the demonstration's configured values, not universal AWS defaults.

#### **Monitoring metrics**

CloudWatch can help monitor:

* CPU utilization.
* Network in.
* Network out.
* Request count.
* Load Balancer performance.
* Auto Scaling activities.



<figure><img src="../.gitbook/assets/Screenshot 2026-12-20 at 7.38.12 PM.png" alt=""><figcaption></figcaption></figure>



### **11. Practical Auto Scaling Test**

The video demonstrates generating HTTP requests against the ALB DNS endpoint.

The provided example uses a shell loop and `curl` to generate repeated requests.

Conceptually:

```
for i in {1..200}
do
    curl http://YOUR-ALB-DNS-NAME
done
```

Run the request generator repeatedly to produce sufficient traffic for the scaling policy.

#### **Expected results**

1. Requests reach the Application Load Balancer.
2. The ALB distributes traffic to healthy targets.
3. CloudWatch collects request metrics.
4. The high alarm enters the ALARM state.
5. Auto Scaling detects the scaling condition.
6. Desired capacity increases from two to four.
7. New EC2 instances launch.
8. Instances register automatically with `tg1`.
9. Health checks pass.
10. The ALB starts distributing traffic across all four healthy instances.

This demonstrates dynamic infrastructure scaling.

### **12. Auto Scaling Activity Monitoring**

To verify whether Auto Scaling is working:

Navigate to:

**EC2 → Auto Scaling Groups → Select ASG → Activity**

Check:

* Instance launch activities.
* Instance termination activities.
* Scaling policy triggers.
* Failed launch attempts.
* Desired capacity changes.

Then navigate to:

**EC2 → Target Groups → tg1 → Targets**

Verify that:

* New instances are registered.
* Health status changes from `initial` to `healthy`.
* All expected instances are available.

### **13. Resource Cleanup**

At the end of the practical lab, the instructor removes resources to avoid unnecessary AWS charges.

Cleanup sequence:

1. Delete the Auto Scaling Group.
2. Allow connection draining to complete.
3. Verify EC2 instances are terminated.
4. Delete the Application Load Balancer.
5. Delete the Target Group if no longer required.
6. Retain or delete the Launch Template depending on future use.

ImportantDeleting an Auto Scaling Group can terminate its managed EC2 instances depending on its configuration. Check instance protection and termination settings before cleanup.

Also verify that associated resources such as EBS volumes, Elastic IPs and other billable resources are not left running.

### **14. Important differences to remember**

| Component       | Main responsibility                     |
| --------------- | --------------------------------------- |
| EC2             | Runs the application.                   |
| AMI             | Provides the machine image.             |
| Launch Template | Defines how instances are launched.     |
| ASG             | Maintains and scales instance capacity. |
| ALB             | Distributes application traffic.        |
| Target Group    | Identifies backend destinations.        |
| Health Check    | Determines backend availability.        |
| CloudWatch      | Monitors metrics and evaluates alarms.  |

### **15. Complete architecture**



<figure><img src="../.gitbook/assets/Screenshot 2026-12-20 at 7.38.49 PM.png" alt=""><figcaption></figcaption></figure>



The complete request flow:

```
                 INTERNET
                    |
                    v
          Application Load Balancer
                    |
              HTTP / HTTPS
                    |
                    v
               Target Group
                    |
          +---------+---------+
          |                   |
          v                   v
      EC2 Server 1        EC2 Server 2
        AZ-1A                AZ-1B
          |                   |
          +---------+---------+
                    |
             Auto Scaling Group
                    |
                    v
              CloudWatch
                    |
             Scaling Alarms
                    |
                    v
          Scale Out / Scale In
```

### **16. Key interview questions**

**Q1. What is Auto Scaling in AWS?**

A mechanism that automatically adjusts EC2 instance capacity based on configured scaling policies and health requirements.

**Q2. What is the difference between scale-out and scale-in?**

* Scale-out: Increase the number of instances.
* Scale-in: Decrease the number of instances.

**Q3. What is an Application Load Balancer?**

A Layer 7 load balancer that distributes HTTP/HTTPS requests across registered targets.

**Q4. What is a Target Group?**

A logical collection of backend targets to which a Load Balancer forwards traffic.

**Q5. What happens when an EC2 instance becomes unhealthy?**

The Load Balancer stops routing normal traffic to that unhealthy target. The Auto Scaling Group can replace the unhealthy instance according to its health-check configuration.

**Q6. Why deploy EC2 instances across multiple Availability Zones?**

To improve availability and reduce dependence on a single infrastructure location.

**Q7. What is Target Tracking Scaling?**

A scaling policy that adjusts capacity to maintain a selected metric around a specified target value.

**Q8. What is the role of CloudWatch?**

It collects metrics, monitors resource performance, and evaluates alarms that can trigger scaling actions.
