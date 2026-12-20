# A Summary of Daily Cloud Syncs

This is a silly project of mine to track/automate my daily work activity
and syncs to my cloud storage. You can [read a bit more about my setup
here](https://svmiller.com/blog/2025/05/cloud-storage-european-style/).
Every day, I sync my main cloud storage to a backup cloud provider and
log the files transferred, the total size of files transferred, and the
time elapsed to sync my main cloud storage provider to my backup. This
script and repository gathers the last two measures and formats them for
presentation. I have an automated procedure that does this every morning
and uploads to Github.

## Time Elapsed Syncing to Cloud, Daily

![](time-elapsed.png)

## Total Size of Files Transferred, Daily

![](size-transferred.png)

## Total Number of Files Transferred, Daily

![](files-transferred.png)

## Summary of Past 14 Days

    #> # A tibble: 14 × 4
    #>    date       ftransfer stransfer   elapsed
    #>    <date>         <dbl> <chr>       <chr>  
    #>  1 2026-12-06        42 19.225 MiB  4m22.6s
    #>  2 2026-12-07       119 45.962 MiB  4m27.2s
    #>  3 2026-12-08        76 11.350 MiB  4m22.7s
    #>  4 2026-12-09        68 366.832 KiB 4m33.6s
    #>  5 2026-12-10        45 1.082 MiB   4m28.6s
    #>  6 2026-12-11        39 6.002 MiB   4m32.0s
    #>  7 2026-12-12        57 12.802 MiB  4m20.9s
    #>  8 2026-12-13        75 19.834 MiB  4m23.0s
    #>  9 2026-12-14         9 25.186 KiB  4m28.5s
    #> 10 2026-12-15        12 5.198 MiB   4m22.1s
    #> 11 2026-12-16        13 5.010 MiB   4m29.1s
    #> 12 2026-12-17         0 <NA>        4m7.5s 
    #> 13 2026-12-18         2 199.274 KiB 4m26.1s
    #> 14 2026-12-19         0 <NA>        4m24.9s
