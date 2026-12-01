# Smart Elevator Dispatch · Final Project Milestones

Our Ex3 system already accepts destination calls, assigns elevators in real time, and replays the outcome in a simulator connected to an ESP32. The final project uses that system to answer one question: **Can we change our allocator so passengers reach their destinations sooner than they do with both our current algorithm and a published destination-dispatch algorithm on a different dataset?**

## What we will compare

| Policy | Role in the experiment |
| --- | --- |
| Current Ex3 allocator | Freeze the working version before making changes. This measures the gain over our own submission. |
| Best Insertion (BI) | Implement the method described by Benjamin Hiller and Andreas Tuchscherer. BI tries feasible insertions into scheduled elevator routes and chooses the car and insertion with the lowest increase in cost. |
| Our revised allocator | Start with Ex3 and change one dispatch decision motivated by a failure we observe on development traffic. Run it through the same allocator interface. |

**Paper.** Hiller and Tuchscherer, *Real-Time Destination-Call Elevator Group Control on Embedded Microcontrollers*. Section 3 describes BI, Figure 1 gives a route-repair example, and Section 4 evaluates traffic generated with Elevate. The authors describe a cost based on waiting and travel times but give limited detail about its weighting. We will publish our scoring rule and describe the comparator as our implementation of BI. [Paper, ZIB Report 07-26 (PDF)](https://webdoc.sub.gwdg.de/ebook/serien/ah/ZIB/ZR-07-26.pdf)

**Proposed new dataset.** Use the external scenario CSVs in the ElevatorSimulation repository. Its documented scenarios include morning rush, lunchtime and a town hall, with one row per passenger call. These are synthetic request traces from a separate project. We will use its input calls and run all three policies in our Ex3 simulator. [Dataset repository and scenario descriptions](https://github.com/durukahyaoglu/ElevatorSimulation)

## Milestones

| Milestone | Work | Done when |
| --- | --- | --- |
| 1 · Freeze Ex3 | Tag the working commit and save one original request trace, building configuration and expected output. Record what the current allocator considers when choosing a car. | Replaying the trace reproduces the assignments and stop log. We can trace one passenger from call to destination and verify their journey time by hand. |
| 2 · Import the new traffic | Pin the dataset revision. Map source time, floor numbers and passenger IDs to the Ex3 inputs. Check for overlap with the original assignment data. Record how the new traces differ in arrival bursts, trip direction and repeated destinations. | A manifest lists each file, case, request count, floor range, time unit and split. Every valid input row becomes one request. Rejected rows have a recorded reason. Reserve entire scenarios for final testing before tuning. |
| 3 · Establish both baselines | Add BI through the same interface as Ex3. Test fixed car assignments, pickup before drop-off, capacity and the no-turn rule for onboard passengers. Reproduce the paper’s Figure 1 insertion and document any differences in boarding rules or scoring. | Both baselines finish the same development traces. Save passenger-level times and identify a specific trace where a dispatch choice delayed a group of passengers. |
| 4 · Improve one decision | Implement one change tied to the observed delay. The first candidate is to reserve coverage at a busy origin when a burst is forming, as described below. Choose any parameters using development scenarios only. | A replay shows which call was assigned differently, who gained or lost time, and by how much. Switching the change off reproduces Ex3. Freeze the revised policy before opening the final test results. |
| 5 · Run the comparison | Replay every held-out scenario with all three frozen policies. Use identical building physics, initial car positions, capacities, event order and requests for each paired run. Let each simulation finish serving its last passenger. | Publish the per-scenario results, pooled result, worst regression and completed/requested counts. Rerun the original Ex3 trace to check what the change costs or saves on familiar traffic. |
| 6 · Verify on the ESP32 and report | Send recorded request and car-state sequences over the existing wireless connection. Check the board’s decisions against the PC version, then do one complete simulator run with the ESP32 making the decisions. | Report decision mismatches, on-device computation time, end-to-end response time and deadline misses against the existing system budget. Include one command or documented procedure to reproduce the comparison and demo. |

## First algorithm experiment

During a burst of calls from the lobby, Ex3 might send the last nearby car away to serve a single request, leaving the next group to wait for a distant car. First check the replay for that sequence. If it occurs, score each feasible assignment using the existing Ex3 score plus a penalty for leaving a busy origin without nearby service. Estimate demand from calls already received in a rolling window. One simple penalty is the recent arrival rate at that floor multiplied by the forecast window and the extra seconds until the next car with space can serve it. This estimates the passenger-seconds the decision may cost. Express the base score in compatible units and set the penalty weight to zero for the control run.

The same rule could hurt during quiet periods or when demand switches floors. Include those situations in the comparison. If the development traces show a different bottleneck, record that evidence and replace the candidate before tuning starts.

## How we decide whether it worked

For passenger *i*, journey time is the time from **call to drop-off**. This is what Ex3 calls “overall waiting time.” Also record **call to pickup** separately so that improvements in the ride do not hide longer waits at the landing.

| Result to report | Calculation or check |
| --- | --- |
| Primary outcome | Sum all passenger journey times in seconds. Divide by the number of passengers for the pooled mean. Every policy serves the same passengers. |
| Improvement over each baseline | Compute separately for Ex3 and BI: `100 × (baseline total − revised total) / baseline total`. A positive number means shorter journeys. |
| Service quality | Report mean and 95th-percentile pickup wait, 95th-percentile journey time and completed/requested passengers for each trace. Flag any incomplete run. |
| Online execution | Each allocator sees only calls released by the current simulation time. Fix tie-breaking and the conversion from dataset ticks to simulation time. Record p95 and maximum ESP32 decision latency. |

The performance goal is a lower pooled journey time than **both** baselines on the held-out data, with every passenger served and the existing ESP32 deadline met. Break out the results by scenario even if the pooled gain is positive. With only a few independent scenarios, describe the measured differences on those traces and leave broader generalization open.

**Final deliverable.** A tagged version of the existing project with the dataset manifest and adapter, three selectable allocators, replay instructions, and a short results report. The report should say which policy won, by how much, which traffic patterns explain the result, and whether the gain survived deployment on the ESP32.
