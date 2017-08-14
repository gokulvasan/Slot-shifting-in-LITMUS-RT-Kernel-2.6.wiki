# OVERVIEW

* we tried to implement Slot shifting as a platform independent framework,
* where porting to any RTOS is made possible by simple filling of platform dependent plugin functions.
* The framework design approach is made scalable, i.e. framework is designed with
* scalable data handling class which can be tuned to either Global/partioned/hybrid selection function.
* Algorithmic part is also made scalable, i.e. the functions in algorithmic part are very much made disassociated enabling the replacing of any core functionality with other.

# The Slot shifting: Algorithm itself
* The Algorithm Works in 2 phases.
* Offline Phase.
* Online Phase.
* In the following we define a **function** as follows x ↦ f(x). i.e. defined by a formula or algorithm that tells how to compute the output for a given input.
* Fundamentals of online Selection Function is **EDF**.
* The Decision Function is based on uniform time intervals called **SLOTS**.
## OFFLINE PHASE
* Basic schedulable test is done on periodics.
* A layer of certainty is applied on periodics called Interval notated as I defined with following terms.
* End(I) : deadline(Ji). i ∈ all jobs with same deadline
* Est(I) : min ( est(Ji)). i ∈ all jobs with same deadline
* Start(I): max( est(Ii), end(Ii­1))
* Length(I): | Ii | ➔ End(Ii) – Start(Ii).
* SC(I) : | Ii | ­ ∑WCET(Ji) + min(SC(Ii+1),0) , Spare Capacity of the interval I

______So Basic record of interval looks like:______
SNIPPET 1: Basic Overview of interval

```
    struct interval {
        int id; /// unique ID for the interval`
        int start; /// start of interval`
        int end; ///end of interval`
         int sc; /// spare capacity of interval`
         list *jobs; /// list of jobs that belong to this interval`
         list *nxt; /// reference to next interval / NULL`
    };

PS: This is a basic structure independent of platform, real implementation is much more elaborate.`

```

SNIPPET2: OFFLINE_PHASE: Overview of Function Create interval


