### Biweekly DAQ Integration Agenda:

Please come to the DAQ Integration meeting if your subsystem needs support from the TDAQ Project team toward a KPP deliverable. This could be support on otsdaq/artdaq, ROC firmware, DTC, CFO, timing, optical fibers, DCS/EPICS, etc..


Each subsystem has identified a POC:


Tracker (Pasha)
Calo (Luca)
CRV (Simon)
exMon (Andrei)
STM (George S.)


Each subsystem's representative will be asked to give a brief (e.g., 5-minute) update on support they need or anticipate (2-week horizon).


At this meeting, the TDAQ Project team will present open requests/issues and their priorities/progress.


-- CRV (Simon). Focus last two weeks at Wideband artdaq chain. Then worked on sync tool at Global Run. Want to measure readout latency (at Wideband), and try Prefetch mode. Interested in progressing “nearline” sync monitoring/feedback. Will investigate artdaq error propagation available tools.
 - New Issues: 
 - Feature Requests:
 - Documentation Requests: Subrun handling/functionality/examples. Examples for detectors using tagged repository versions.


-- Tracker (Pasha) - Exploring artdaq (running into issues with subruns, input rate limits, dispatcher clients). Client functionality can cause conflicts with each other? Choosing prescale? Running into issues with separate configure job of ROC. Preparing to scale up Lab 3 readout tests. At HEERC, Vadim will try to get injection working in next couple weeks.
 - New Issues: need at least one server to read train station. Plan is for Joe/Jason to bring 2 DAQ servers from the DAQ room.
 - Feature Requests:
 - Documentation Requests: How to avoid client/dispatcher conflicts?


-- Calo (Luca) - Slightly slower pace with people leaving. Successfully got Oxford test beam going in parallel with Global Run. Plan for next two weeks is transfer lessons from GR to Sidet test: add dqm and trigger modules, and EPICS. Working to setup a shifter station. Want to follow up with Monica on BER in Block Data transfers.
 - New Issues: would like Antonio support for EPICS. Support for setting up a shifter station. Support on “Super Orchestration” during runs. Support on BER test validation.
 - Feature Requests:
 - Documentation Requests:




-- ExtMon (Andrei) - not present


-- STM (George) - Trying to understand new signal injection shape (would like to take runs with/without attenuator). On last day of GR, STM readout path was saturating at ~4K events, and was dropping last event in sequence of 20K events - will investigate. 
 - New Issues: 
 - Feature Requests:
 - Documentation Requests:


-- artdaq (Eric) - Few bugs identified in GR4, will work to make new release, tag of everything (CMake changes). Started purchase process for 2 new servers (looking like 6 month lead time).
TDAQ Issue Tracker: https://github.com/orgs/Mu2e/projects/6/views/1


--  Muon Beamline - Received first 5 feedthroughs, 1 has an issue. 6th feedthrough shipped.


-- Solenoids - Quence data persistence (archived permanently) and available for quick analysis/recovery. Darryl Orris engaged Ray and Eric (FTS might be solution, ~20 minutes to availability on dcache).


-- DTC/CFO - Luca requested killing ROC if dead (10x timeouts). Monica requested a quick diagnostic DCS ROC read/write executable. CFO firmware no planned changes. DTC firmware will work on hardware event building throughput tests. 
 - Documentation Requests: Counter support. Light gray color in User Guide means not there.


-- RTF - Injected pulse control. Ethernet control is back. So much more flexibility. Thinking of adding emulator RF-0 marker.


-- Accelerator - MI60 system would be source of Delivery Ring RF-0 marker, delays - expected to be up in May 2025.
