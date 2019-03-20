The drafts after draft-ietf-tcpm-cubic-07.txt and the rfc8312 describe about "t" in (Eq. 1):
The window growth function of CUBIC uses the following function:
 
   * W(t) = C*(t-K)^3 + W_max (Eq. 1)
 
   * where C is a constant fixed to determine the aggressiveness of window growth in high BDP networks, **t is the elapsed time from the beginning of the current congestion avoidance,**

This new update is different from all previous drafts. However, the current FreeBSD cubic implementation still uses the old formula "t is the elapsed time from the last window reduction".

So a iperf2 test reveals the problem in a network condition: 10ms link delay, 1Gbps link bandwidth, 0.0001 packet drop rate.

This [siftr log file](https://github.com/ccui1000/freebsd-tcp/blob/stable/11/test_logs/siftr_693001616.log) shows
the issue: ![](https://github.com/ccui1000/freebsd-tcp/blob/stable/11/images/before_t_patch_cwnd_plot.png)

Then, this [siftr log file](https://github.com/ccui1000/freebsd-tcp/blob/stable/11/test_logs/siftr_2050219969.log) shows after applying the [patch](https://github.com/ccui1000/freebsd-tcp/blob/stable/11/test_logs/freebsd_cubic_t_issue.patch), the cwnd growth is: ![](https://github.com/ccui1000/freebsd-tcp/blob/stable/11/images/after_t_patch_cwnd_plot.png)

However, there still remains some different issues.