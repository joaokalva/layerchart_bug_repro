<script lang="ts">
    import { Chart, Layer, Axis, Area } from 'layerchart'

    const mydata = [
  {
    "date": new Date('2025-12-02T23:00:00.000Z'),
    "value": 70
  },
  {
    "date": new Date('2025-12-03T23:00:00.000Z'),
    "value": 79
  },
  {
    "date": new Date('2025-12-04T23:00:00.000Z'),
    "value": 82
  },
  {
    "date": new Date('2025-12-05T23:00:00.000Z'),
    "value": 88
  },
  {
    "date": new Date('2025-12-06T23:00:00.000Z'),
    "value": 74
  },
  {
    "date": new Date('2025-12-07T23:00:00.000Z'),
    "value": 82
  },
  {
    "date": new Date('2025-12-08T23:00:00.000Z'),
    "value": 59
  },
  {
    "date": new Date('2025-12-09T23:00:00.000Z'),
    "value": 87
  },
  {
    "date": new Date('2025-12-10T23:00:00.000Z'),
    "value": 68
  },
  {
    "date": new Date('2025-12-11T23:00:00.000Z'),
    "value": 67
  },
  {
    "date": new Date('2025-12-12T23:00:00.000Z'),
    "value": 56
  },
  {
    "date": new Date('2025-12-13T23:00:00.000Z'),
    "value": 67
  },
  {
    "date": new Date('2025-12-14T23:00:00.000Z'),
    "value": 65
  },
  {
    "date": new Date('2025-12-15T23:00:00.000Z'),
    "value": 75
  },
  {
    "date": new Date('2025-12-16T23:00:00.000Z'),
    "value": 89
  },
  {
    "date": new Date('2025-12-17T23:00:00.000Z'),
    "value": 81
  },
  {
    "date": new Date('2025-12-18T23:00:00.000Z'),
    "value": 83
  },
  {
    "date": new Date('2025-12-19T23:00:00.000Z'),
    "value": 75
  },
  {
    "date": new Date('2025-12-20T23:00:00.000Z'),
    "value": 64
  },
  {
    "date": new Date('2025-12-21T23:00:00.000Z'),
    "value": 54
  },
  {
    "date": new Date('2025-12-22T23:00:00.000Z'),
    "value": 82
  },
  {
    "date": new Date('2025-12-23T23:00:00.000Z'),
    "value": 72
  },
  {
    "date": new Date('2025-12-24T23:00:00.000Z'),
    "value": 75
  },
  {
    "date": new Date('2025-12-25T23:00:00.000Z'),
    "value": 69
  },
  {
    "date": new Date('2025-12-26T23:00:00.000Z'),
    "value": 97
  },
  {
    "date": new Date('2025-12-27T23:00:00.000Z'),
    "value": 65
  },
  {
    "date": new Date('2025-12-28T23:00:00.000Z'),
    "value": 93
  },
  {
    "date": new Date('2025-12-29T23:00:00.000Z'),
    "value": 50
  },
  {
    "date": new Date('2025-12-30T23:00:00.000Z'),
    "value": 87
  },
  {
    "date": new Date('2025-12-31T23:00:00.000Z'),
    "value": 53
  }
]
</script>

<p>This page contains a layerchart graph</p>

<div class="h-[300px]">
  <Chart
    data={mydata}
    x="date"
    y="value"
    yDomain={[0, null]}
    yNice
    padding={{ left: 16, bottom: 24 }}
  >
    <Layer type="svg">
      <Axis placement="left" grid rule />
      <Axis placement="bottom" rule />
      <Area
        line={{ class: "stroke-2 stroke-primary" }}
        class="fill-primary/30"
      />
    </Layer>
  </Chart>
</div>