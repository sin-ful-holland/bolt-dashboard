import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px

# Dummy dataset
data = pd.DataFrame({
    'Story ID': np.repeat(["Story_A", "Story_B", "Story_C"], 5),
    'Slide': list(range(1, 6)) * 3,
    'Country': np.random.choice(['Estonia', 'Poland', 'Kenya', 'Lithuania'], 15),
    'Platform': np.random.choice(['iOS', 'Android'], 15),
    'Banner Impressions': np.random.randint(1000, 5000, 15),
    'Banner CTR (%)': np.round(np.random.uniform(0.5, 5.0, 15), 2),
    'Story Opens': np.random.randint(500, 4000, 15),
    'Slide Reach Rate (%)': np.round(np.random.uniform(40, 100, 15), 2),
    'Completion Rate (%)': np.round(np.random.uniform(20, 90, 15), 2),
    'CTA Clicks': np.random.randint(50, 1000, 15),
    'Conversions': np.random.randint(10, 500, 15)
})

# Dashboard Title
st.title("Bolt Stories Performance Dashboard")

# Filters
country_filter = st.sidebar.multiselect("Select Country", options=data['Country'].unique(), default=data['Country'].unique())
platform_filter = st.sidebar.multiselect("Select Platform", options=data['Platform'].unique(), default=data['Platform'].unique())
story_filter = st.sidebar.multiselect("Select Story", options=data['Story ID'].unique(), default=data['Story ID'].unique())

filtered_data = data[
    data['Country'].isin(country_filter) &
    data['Platform'].isin(platform_filter) &
    data['Story ID'].isin(story_filter)
]

# KPIs
st.subheader("Key Metrics")
col1, col2, col3, col4 = st.columns(4)
col1.metric("Total Banner Impressions", f"{filtered_data['Banner Impressions'].sum():,}")
col2.metric("Avg Banner CTR (%)", f"{filtered_data['Banner CTR (%)'].mean():.2f}")
col3.metric("Total Story Opens", f"{filtered_data['Story Opens'].sum():,}")
col4.metric("Avg Completion Rate (%)", f"{filtered_data['Completion Rate (%)'].mean():.2f}")

# Slide Drop-off Chart
st.subheader("Slide Drop-off per Story")
fig = px.line(filtered_data, x='Slide', y='Slide Reach Rate (%)', color='Story ID', markers=True, title="Slide Reach Rate Trend")
st.plotly_chart(fig)

# Completion Rates by Country
st.subheader("Completion Rates by Country")
fig2 = px.bar(filtered_data.groupby('Country')['Completion Rate (%)'].mean().reset_index(),
              x='Country', y='Completion Rate (%)', title="Avg Completion Rate by Country")
st.plotly_chart(fig2)

# CTA Clicks vs Conversions
st.subheader("CTA Clicks vs Conversions")
fig3 = px.scatter(filtered_data, x='CTA Clicks', y='Conversions', color='Story ID', size='Banner Impressions',
                  hover_data=['Country', 'Platform'], title="CTA Clicks vs Conversions")
st.plotly_chart(fig3)

# Data Table
st.subheader("Detailed Data Table")
st.dataframe(filtered_data)
