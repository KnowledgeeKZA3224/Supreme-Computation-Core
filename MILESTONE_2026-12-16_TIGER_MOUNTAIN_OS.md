# Tiger Mountain OS · From a rule to a bootable system

**December 16, 2026 · Knowledgee KZA · Supreme Computation**  
**TigerOS 0.6 · Debian 13.8 · x86-64 · Xfce**

> Nothing Executes Until It Proves Itself.

What happens when two garden crews plan around the same piece of equipment, the office loses connectivity, and a different person opens the computer the next morning?

Tiger Mountain OS brings three parts of that problem together. The computer can start offline. A governed change can be stopped if the facts behind it have changed. The person who comes back after a restart can check what the system accepted. Each of those claims has a specific test below.

**The engineering milestone** is a custom Linux distribution that carries Supreme Computation's decision process onto the machine. Debian supplies the operating system base. The project integrates a branded boot path and desktop, a local controller, a transactional engine, verifiable receipts and a Linux kernel enforcement check for a selected process. AWS CodeBuild supplied build infrastructure. The virtual machines ran the recorded offline checks with networking disabled.

[Garden experiment](#two-crews-one-tiller) · [Eight checks](#one-decision-eight-checks) · [Boot evidence](#what-survived-a-restart) · [Economics](#the-christmas-gift) · [Verification](#reproduce-the-garden-experiment)

## Two crews, one tiller

We ran this example against the archived RC1 engine with synthetic data. Both teams prepared their requests against revision 1. Neither team could see the other's pending request.

| Event | Decision | Revision after | Practical consequence |
|---|---|---:|---|
| Register a garden module that allows writes only | PERMIT | 1 | The module declares its permitted operations. |
| Commit the east crew's assignment | PERMIT | 2 | The shared record changes. |
| Submit the west crew's earlier request | HOLD | 2 | The old view cannot silently overwrite the new assignment. |
| Try to delete the assignment | REJECT | 2 | The module does not allow deletion. |
| Retry the exact east request | PERMIT | 2 | The original decision returns without another write. |
| Close and reopen the engine | Verified | 2 | The receipt chain still verifies. |

**The distinction between HOLD and REJECT matters to the crews.** The west crew needs current information and a scheduling decision. Deletion requires different authority. Retrying the east request after a lost response requires neither. Treating all three cases alike would leave staff to reconstruct what happened.

This test catches a stale write. A fresh request could still reassign the tiller. Enforcing a reservation window would require a scheduling rule. The early engine uses a shared revision, so even an unrelated change can cause a HOLD.

## Why this matters to the Tiger Mountain Family

The starting observation was that people carry much of an organization's knowledge. Someone knows how to repair a tool. Someone else knows who can teach a class. A third person knows when a room is available. A questionnaire can surface those connections. The harder question is **when the organization can responsibly act on an answer**.

Suppose a volunteer lists a skill. That tells a coordinator whom to ask. The volunteer still decides whether to accept Friday's assignment. If they withdraw before the schedule is committed, a system working from yesterday's answer should pause. If two coordinators repeat the same confirmed assignment, it should count once.

That is the proposed link between trust, organizational memory and execution. A useful next application would record the minimum information people choose to share, let them correct it, separate a capability from consent to a specific task, and check both again at commitment. The garden experiment demonstrates part of that mechanism. Volunteer profiles, scheduling, digital twins and large-scale agent orchestration remain separate application work. No staff or participant data was needed for these tests.

## One decision, eight checks

The RC1 source evaluates the following conditions together inside a SQLite write transaction. This table describes the actual predicates in that source so readers can distinguish the framework's broader meaning from the code tested here.

| Invariant | Question at commitment | RC1 implementation |
|---|---|---|
| Time | Is the request still live? | Creation time and age within a positive lifetime of at most 300 seconds |
| Continuity | Are we working from the same state? | Proposed revision equals current revision |
| Alignment | Does the stated purpose fit the action? | Recognized operation and matching purpose |
| Genesis | Where did the request originate? | Local issuer identity and a 36-character request ID |
| Boundary | Is the action within scope? | Valid names, registration conditions and declared module operations |
| Reference | Is the underlying record unchanged? | Digest of the referenced prior state matches |
| Causality | Can this request produce a defined change? | Registration constraints, bounded payload or existing deletion target |
| Consciousness | Who is acting? | Actor matches the effective operating-system user ID |

For a new well-formed request, all eight must pass for **PERMIT**. A failed alignment, genesis, boundary or actor check yields **REJECT**. Other failed checks yield **HOLD**. The receipt binds the request hash, checks, decision, sequence, previous link and revisions with HMAC-SHA256. Verification depends on protecting the local key. An operating-system ID by itself cannot establish someone's consent.

## What survived a restart

The 0.6 handoff contains two different kinds of boot evidence.

1. **Live media.** BIOS and UEFI screenshots show the boot menus, Xfce desktops and open terminals. A live session can lose changes at shutdown.
2. **Persistent disk.** The disk harness used the ISO filesystem on a disposable GPT disk with an EFI boot partition and ext4 root. The harness booted twice under QEMU with `-nic none`. Its bootloader and test service were fixtures.

The second path exercised the local controller at `/run/tigeros/control.sock`. The test proposed each change, then submitted the proposal and token for commitment.

| Evidence in the 0.6 handoff | Recorded result |
|---|---|
| `checks/control-tests.txt` and `checks/native-control-tests.txt` | Same 23 tests passed in both runs. Nine controller tests, thirteen engine tests and one original gateway test. Includes revocation, cross-actor use, tampering and stale requests. |
| `checks/boot1.txt` | Offline tests passed. Kernel check denied an invocation without a grant. The controller registered a proof module, wrote a sample count of 42 and checked two events. |
| `checks/boot2.txt` | Offline and scoped kernel checks passed again. The probe found revision 2, read back 42 and counted two events without repeating initialization. |
| `engineering/native06` | The probe assertions explain exactly what FIRST_WRITE_PASS, SECOND_BOOT_PASS and CONTROL_PASS mean. |
| `checks/after.txt` | The final read-only filesystem check completed all five passes. Both shutdown logs show a clean lock-directory unmount. |
| `checks/recovery06.log` | Separate engine recovery verified revision 2, two receipts and one sample record. A corrupt key was rejected. |

The kernel evidence covers an authorized command and an unapproved invocation of a selected process on ext4. It does not establish a system-wide gate over every application or the live overlay. Recovery covered the stopped engine directory. Its backup contains key material and must stay private.

## How the build changed

- **Foundation and RC1.** A local Python and SQLite engine established the proposal, decision, state and receipt model. The RC1 archive retained source and tests.
- **0.5.** The local BIOS run reached Xfce. A separate AWS QEMU capture showed a kernel panic even though the capture job completed. A successful screenshot job alone could not establish a successful boot. One shutdown also reported a lock-directory unmount failure.
- **0.6.** The build checked the parent image and branding archive hashes, rebuilt the compressed filesystem and updated both boot paths. The live default uses `maxcpus=1 nohz=off` as a workaround for the timer failure. The root cause remains open. The first EFI disk harness missed the root label. The corrected harness placed the kernel and initrd on the EFI partition and selected the root partition explicitly. Both subsequent disk boots passed.

## The Christmas gift

Knowledgee KZA led the build independently and offered Tiger Mountain OS to the Tiger Mountain Family as a Christmas gift. The offer puts a working software artifact and its engineering history in reach of an organization without charging it a development fee.

| Economic question | Amount | Basis |
|---|---:|---|
| What development fee was offered to the recipient? | **$0** | Gift terms described by the builder |
| What incremental cash expense did the builder report? | **Under $2** | Builder's account, excluding labor and existing tools. No itemized billing reconciliation in the handoff. |
| What might commissioning comparable work cost? | **$25,000–$60,000** | Earlier ChatGPT replacement-cost estimate. No independent appraisal or vendor quote accompanied it. |

The work a comparable bid would need to cover includes Linux image integration, desktop identity, controller and receipt engineering, kernel testing, dual-firmware boot work, debugging, persistence tests, recovery and handoff. A fair comparison would ask each bidder to meet the same acceptance tests and quote ongoing support separately.

The gift removes the proposed development charge. Actual savings depend on what the recipient would otherwise have purchased. A practical way to measure the next return is to track time spent reconciling assignments, duplicate commitments and recovery time before and after adoption.

## Release decision

**Offline virtual-machine evidence established. Staff rollout on HOLD.** Before putting staff records on a machine, verify the installer on a blank spare disk, reboot without the USB, test actual hardware and power management, and restore a complete machine from backup. Assign individual permissions and owners for updates, policy, signing keys and recovery. Record the results against the exact image digest. The handoff contains no provisioned staff accounts or live organizational records.

## Reproduce the garden experiment

From the extracted RC1 archive's `source/` directory, run `python3 -m unittest discover -s tests -v`. The documentation review reran all **13 tests successfully** and executed the following Python in the same directory. It uses disposable data.

```python
from tempfile import TemporaryDirectory
from tigeros import Engine

with TemporaryDirectory() as d:
    e = Engine(d)
    def check(request, decision, revision):
        result = e.execute(request)
        assert result["decision"] == decision and e.revision() == revision
        assert e.verify()
        print(decision, revision)
    check(e.propose("register", "garden", value={
        "name": "garden", "operations": ["put"], "description": "Shared equipment"
    }), "PERMIT", 1)
    def reserve(team):
        return e.propose("put", "garden", "tiller", {"team": team})
    a, b = reserve("east"), reserve("west")
    check(a, "PERMIT", 2)
    check(b, "HOLD", 2)
    check(e.propose("delete", "garden", "tiller"), "REJECT", 2)
    check(a, "PERMIT", 2)
    e.db.close()
    reopened = Engine(d)
    assert reopened.revision() == 2 and reopened.verify()
    reopened.db.close()
```

## Artifact ledger

SHA-256 values allow holders of the private handoffs to identify the exact materials. The ZIP archives passed integrity checks during this review. The ISO digest comes from the 0.6 manifest. The private ISO was not independently downloaded or rebooted for this documentation review.

| Artifact | SHA-256 |
|---|---|
| TigerOS-RC1-source-handoff.tar.gz | `dd3a1d949885419322e866933e8f736aa965d026b5958ca1699026d6269f7351` |
| TigerOS-TMF-exact-branding.tar.gz | `74d14a7c5b9d88de635c4d8e82964ad720f527047387f502ec48e1ab624d36af` |
| TigerOS-0.5-Handoff.zip | `aa4d0c9b3037e6b8ac0d5761e0f77cbb9da5a088f6023805fc99c68961487b52` |
| TigerOS-0.6-Handoff.zip | `710f9971bbbbe71241109ed96103f2661a8a0df298f7cd06d2eabe5002c0bb8d` |
| TigerOS-0.6-integrated-amd64.iso · 4,448,845,824 bytes | `19d301aead7de43c24e1b0b449008039b2a15bf5fe0e81892e446f307c2424f6` |

[Supreme Computation overview](README.md)
