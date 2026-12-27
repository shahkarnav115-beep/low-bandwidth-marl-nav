# Bandwidth Emergent Communication for Cooperative Multi-Agent Navigation under Partial Observability

---

## 1. What Problem Are We Solving?
Imagine **two robots** working together in a busy warehouse. Each robot can only see a **small area right around itself** (limited local vision), so it cannot see the whole warehouse or where its partner is.

To avoid bumping into each other and finish tasks faster, the robots need to **talk to each other**. However, in the real world, wireless communication isn't perfect:
- **Limited Bandwidth:** You can't send huge amounts of data every second—sometimes you can only send a tiny code (like **1, 2, or 4 bits**).
- **Dropped Messages:** Wireless signals sometimes fail, causing random messages—or several messages in a row (**burst loss**)—to disappear.

**Our Main Question:**  
*How little information can two cooperating AI robots send to each other—and still work well together when messages randomly drop?*

---

## 2. How Our Setup Works

### The Warehouse Environment
- **Map:** A **12×12 or 16×16 grid** warehouse that changes layout each episode (randomly generated).
- **Obstacles:** Both **fixed shelves** and **moving obstacles** (like other carts).
- **2 Cooperative Agents:** Each robot only sees a **small local box** around itself.
- **Tasks that require teamwork:** We design tasks where robots *cannot* easily succeed alone—for example, yielding in narrow aisles, splitting up to take different routes, or one robot pressing a switch to unlock a shared goal for both.

### The Learning Method (Same AI Brain Across All Tests)
We use **MAPPO** (*Multi-Agent Proximal Policy Optimization*) as our RL algorithm:
- **During training:** A shared "coach" (centralized critic) sees both robots so they can learn good teamwork.
- **During testing/execution:** Each robot acts **on its own** using only what it sees locally + any message it receives from its partner.
- We also give each robot a simple **memory (GRU)** so it remembers what it saw a few steps ago, and we keep this exact same AI brain across all tests so our comparison is fair.

### The 3 Communication Modes We Compare
1. **No Communication (0 bits):** Robots cannot talk at all.
2. **Full-Precision Communication (e.g., 8 numbers / 256 bits):** Robots send rich, detailed continuous vectors every step.
3. **Learned Discrete Communication (1-bit, 2-bit, or 4-bit):** Robots must compress their message into a tiny **codebook**—just **2 symbols (1-bit)**, **4 symbols (2-bit)**, or **16 symbols (4-bit)**. Nobody tells the robots what the symbols mean; they invent their own "mini-language" during training (using a math trick called *Gumbel-Softmax* so the neural network can learn discrete choices).

---

## 3. What Experiments We Will Run

1. **Experiment A — How Small Can the Message Be?**  
   Compare **No-Comm (0 bits)** vs. **1-bit, 2-bit, 4-bit** vs. **Full-Precision (256-bit)** to see how much we can compress messages before teamwork breaks down.

2. **Experiment B — What Happens When Messages Drop?**  
   Test the trained robots when **0%, 10%, 30%, or 50%** of their messages are randomly lost.

3. **Experiment C — Can They Handle New Situations? (Generalization)**  
   Train the robots in one setting (for example, 10% random message loss) and test them in **unseen conditions**:
   - New warehouse layouts and starting positions
   - Higher packet loss (e.g., 30% loss)
   - **Burst loss** (several messages lost in a row, like a temporary Wi-Fi blackout)

4. **Experiment D — What Do the Learned Symbols Mean?**  
   Check whether the robots' invented symbols actually mean something—for example, does Symbol 1 appear when a robot sees a blocked aisle, and does the partner change direction after hearing it?

### How We Measure Success
We run every experiment across **12–16 random seeds** (so results aren't due to luck) and track:
- **Joint Success Rate:** Did *both* robots finish the task?
- **Collision Rate:** How often did they crash?
- **Average Steps:** How fast did they finish?
- **Team Reward & Bandwidth Used:** Total score vs. bits sent per episode.
- **Statistical Checks:** Standard tests (like *t*-tests) to prove the differences are real.

---

## 4. Reference Papers to Read & Verify
- **AsynCoMARL (AAMAS 2025):** Asynchronous cooperative MARL under limited communication.
- **Zhu et al. (JAAMAS 2024):** Survey of multi-agent deep RL with communication.
- **MAGI (AAAI 2024):** Robust communication using Graph Information Bottleneck.
- **Dynamic Communication via IB (IEEE GLOBECOM 2024):** Adaptive bandwidth control.
- **ClusterComm (ICAART 2024):** Discrete communication by clustering internal states.
- **RGMComm (AAAI 2024):** Few-bit discrete communication and return-gap minimization.
- **Event-Triggered Communication (IEEE TNNLS 2023):** Bandwidth-limited event-triggered MARL.
- **Emergent Quantized Communication (AAAI 2023):** Learning discrete messages via quantization.
- **Classics:** **TarMAC** (ICML 2019), **DIAL/RIAL** (NeurIPS 2016), **CommNet** (NeurIPS 2016).  
*(Note: A few additional 2023–2025 papers will be verified for exact author/venue details before writing the paper.)*
