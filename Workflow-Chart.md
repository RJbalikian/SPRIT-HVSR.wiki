```mermaid 

flowchart TD

    subgraph inst_inputs
        direction TB

        site
        network
        station
        loc
        channels
        instrument
        metapath
    end

    subgraph acqDT
        direction TB

        acq_date
        starttime
        endtime
        tzone
    end

    subgraph acqLoc
        direction TB

        xcoord
        ycoord
        elevation
        input_crs
        output_crs
        elev_unit
        depth
    end

    subgraph procParams
        direction TB
        hvsr_band
        peak_freq_range
        processing_parameters
    end

    subgraph IP["Input Parameters"]
        direction LR

        
        inst_inputs
        acqDT
        acqLoc
        procParams
    end

    subgraph FD["Fetch Data"]
        direction TB

        source
        trim_dir
        export_format
        detrend
        detrend_order
        update_metadata
        plot_input_stream
    end

    subgraph CA["Calculate Azimuth"]
        azimuth_angle
        azimuth_type
        azimuth_unit
        show_az_plot
    end

    subgraph RN["Remove Noise"]
        remove_method
        sat_percent
        noise_percent
        sta
        lta
        stalta_thresh
        warmup_time
        cooldown_time
        min_win_size
        remove_raw_noise
        show_stalta_plot
    end

    subgraph PPSD["obspy...PPSD"]
        direction TB
        stats
        metadata
        skip_on_gaps
        db_bins
        ppsd_length
        overlap
        special_handling
        period_smoothing_width_octaves
        period_step_octaves
        period_limits
    end

    subgraph GP["Generate PPSDs"]
        direction LR
        azimuthal_ppsds
        PPSD
    end

    subgraph PH["Process HVSR"]
        method
        smooth
        freq_smooth
        f_smooth_width
        resample
        outlier_curve_rmse_percentile
    end

    subgraph ROC["Remove Outlier Curves"]
        rmse_thresh
        use_percentile
        use_hv_curve
        show_outlier_plot
    end

    subgraph CP["Check Peaks"]
        hvsr_band_cp["hvsr_band"]
        peak_selection
        peak_freq_range_cp["peak_freq_range"]
        azimuth
    end

    subgraph GR["Get Report"]
        plot_type
        azimuth_gr["azimuth"]
        csv_overwrite_opt
        no_output
        report_format
        export_path_GR["export_path"]
    end

    subgraph EX["Exports"]
        ext
        export_path_EX["export_path"]
        
    end

    data[("Data\n(Ambient Seismic Data)")]
    instResp[("Metadata\n(Instrument Response)")]

    data-->IP
    instResp-->IP

    IP-->FD
    FD-.->CA
    FD-.->RN
    CA-.->RN
    CA-.->GP
    RN-.->GP
    FD-.->GP
    GP-->PH
    PH-.->ROC
    ROC-.->CP
    PH-.->CP
    CP-->GR
    GR-.->EX
    EX-.->exportedData[("'Pickled' Data File")]
    EX-.->expProcSettings[("Processing Settings")]
    EX-.->expInstSettings[("Instrument Settings")]
    EX-.->reportTypes
    export_path_GR-.->reportTypes
    report_format-.->reportTypes

    subgraph reportTypes["Report Types"]
        HV_Plot[("HV Plot")]
        CSV_Report[("CSV Table")]
        Print_Report[("Print Report")]
    end
```