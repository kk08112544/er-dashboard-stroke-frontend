<template>
  <q-page class="dashboard-page">
    <!-- ═══ Hero Header ═══ -->
    <div class="hero-header">
      <div class="hero-decor hero-decor--1"></div>
      <div class="hero-decor hero-decor--2"></div>
      <div class="hero-decor hero-decor--3"></div>
      <div class="hero-inner">
        <div class="hero-text">
          <div class="hero-eyebrow">
            <span class="hero-dot"></span>ระบบตัวชี้วัด Stroke Fast Track
          </div>
          <div class="hero-title">Dashboard</div>
          <div class="hero-subtitle">
            {{ sheetTitle
            }}<template v-if="hospital"> · {{ hospital }}</template> · ปีงบประมาณ
            พ.ศ. {{ fiscalYear ?? "—" }}
          </div>
        </div>
      </div>

      <div class="card-row" :style="{ '--cols': summaryCards.length }">
        <div
          v-for="(card, ci) in summaryCards"
          :key="card.key"
          class="stat-card"
          :class="{ 'stat-card--counting': card.animating }"
          :style="{ '--delay': ci * 0.12 + 's' }"
        >
          <div class="stat-card__shine"></div>
          <div
            class="stat-card__icon"
            :style="{ background: card.iconBg }"
            :class="{ 'stat-card__icon--pulse': card.animating }"
          >
            <q-icon
              :name="card.icon"
              size="24px"
              :style="{ color: card.color }"
            />
          </div>
          <div class="stat-card__body">
            <span class="stat-card__label">{{ card.label }}</span>
            <div class="stat-card__row">
              <span
                class="stat-card__value"
                :class="{ 'stat-card__value--counting': card.animating }"
                :style="{ color: card.color }"
              >
                <template v-if="!overview">—</template>
                <template v-else>{{ card.display }}</template>
              </span>
              <span class="stat-card__unit">{{ card.unit }}</span>
            </div>
            <span v-if="card.hint" class="stat-card__hint">{{
              card.hint
            }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- ═══ Content ═══ -->
    <div class="content-area">
      <!-- Filter -->
      <div class="filter-bar">
        <div class="filter-bar__label">
          <q-icon name="tune" size="18px" color="grey-7" />
          <span>ตัวกรอง</span>
        </div>
        <div class="filter-bar__fields">
          <q-select
            v-model="fiscalYear"
            :options="filteredFiscalYearOptions"
            label="ปีงบประมาณ"
            outlined
            dense
            emit-value
            map-options
            use-input
            hide-selected
            fill-input
            input-debounce="0"
            :loading="loadingYears"
            class="filter-field fiscal-field"
            popup-content-class="filter-popup"
            @filter="filterFiscalYear"
          >
            <template #prepend>
              <q-icon name="search" size="18px" color="grey-6" />
            </template>
            <template #no-option>
              <q-item>
                <q-item-section class="text-grey">ไม่พบปีงบประมาณ</q-item-section>
              </q-item>
            </template>
          </q-select>

          <q-select
            v-model="selectedMonth"
            :options="filteredMonthOptions"
            label="เดือน"
            outlined
            dense
            emit-value
            map-options
            use-input
            hide-selected
            fill-input
            input-debounce="0"
            clearable
            class="filter-field month-field"
            popup-content-class="filter-popup"
            @filter="filterMonth"
          >
            <template #prepend>
              <q-icon name="search" size="18px" color="grey-6" />
            </template>
            <template #no-option>
              <q-item>
                <q-item-section class="text-grey">ไม่พบเดือน</q-item-section>
              </q-item>
            </template>
          </q-select>
        </div>
      </div>

      <!-- Error -->
      <transition name="fade">
        <div v-if="errorMsg" class="alert alert--error">
          <q-icon name="error_outline" size="20px" />
          <span class="alert__text">{{ errorMsg }}</span>
          <q-btn flat dense no-caps label="ลองใหม่" @click="fetchAll" />
        </div>
      </transition>
      <transition name="fade">
        <div
          v-if="!errorMsg && summary && summary.monthsWithData === 0"
          class="alert alert--info"
        >
          <q-icon name="info" size="20px" />
          <span class="alert__text">
            ปีงบ {{ summary.fiscalYear }} ยังไม่มีจำนวนรายในชีต
            ตัวชี้วัดร้อยละจึงยังคำนวณไม่ได้
          </span>
        </div>
      </transition>

      <!-- ═══ Monthly Line Chart + Pie ═══ -->
      <div class="panel">
        <div class="panel__head">
          <div>
            <div class="panel__title">
              <q-icon
                name="show_chart"
                size="20px"
                color="indigo-5"
                class="q-mr-xs"
              />
              ร้อยละตัวชี้วัดรายเดือน
            </div>
            <div class="panel__sub">
              {{
                selectedIndicator
                  ? `ตัวชี้วัด ${selectedIndicator.code} · ${selectedIndicator.name}`
                  : "—"
              }}
            </div>
          </div>
          <div class="legend-inline">
            <span
              class="legend-inline__dot"
              :style="{ background: COLOR.pass }"
            ></span>
            <span class="legend-inline__text">ผ่านเป้า</span>
            <span
              class="legend-inline__dot"
              :style="{ background: COLOR.fail, marginLeft: '12px' }"
            ></span>
            <span class="legend-inline__text">ต่ำกว่าเป้า</span>
          </div>
        </div>

        <div class="tab-row">
          <button
            v-for="ind in percentIndicators"
            :key="ind.code"
            type="button"
            class="tab-chip"
            :class="{ 'tab-chip--on': selectedCode === ind.code }"
            @click="selectedCode = ind.code"
          >
            ตัวชี้วัด {{ ind.code }}
            <q-tooltip max-width="300px">{{ ind.name }}</q-tooltip>
          </button>
        </div>

        <div class="chart-combo">
          <div class="chart-combo__bar">
            <div class="panel__canvas panel__canvas--monthly">
              <canvas ref="monthlyChartRef"></canvas>
            </div>

            <!-- ── สรุปตัวชี้วัดที่เลือก ── -->
            <div
              v-if="indSum"
              class="ind-sum anim-fade-in"
              :key="'sum-' + selectedCode + '-' + kpiAnimKey"
              :style="{ '--accent': ringColor(indSum.status) }"
            >
              <div class="ind-sum__head">
                <q-icon name="summarize" size="18px" color="indigo-5" />
                สรุปตัวชี้วัด {{ indSum.code }}
              </div>

              <div v-if="indSum.empty" class="hbar__empty">
                ยังไม่มีข้อมูลรายเดือนของตัวชี้วัดนี้
              </div>

              <template v-else>
                <div class="ind-sum__grid">
                  <div class="ind-sum__tile ind-sum__tile--main">
                    <span class="ind-sum__label">ค่าทั้งปีงบ</span>
                    <span class="ind-sum__big"
                      >{{ fmtPct(indSum.value) }}<small>%</small></span
                    >
                    <span
                      class="status-pill"
                      :class="`status-pill--${indSum.status}`"
                    >
                      <q-icon :name="statusIcon(indSum.status)" size="13px" />
                      {{ statusLabel(indSum.status) }}
                    </span>
                    <span class="ind-sum__sub"
                      >{{ fmtNum(indSum.numerator) }} /
                      {{ fmtNum(indSum.denominator) }} ราย</span
                    >
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label">เป้าหมาย</span>
                    <span class="ind-sum__val">{{
                      indSum.target ? indSum.target.label : "ไม่มีเป้า"
                    }}</span>
                    <span
                      v-if="indSum.gap !== null"
                      class="ind-sum__sub"
                      :class="indSum.gap >= 0 ? 'txt-pass' : 'txt-fail'"
                    >
                      {{ indSum.gap >= 0 ? "เกินเป้า" : "ขาดอีก" }}
                      {{ Math.abs(indSum.gap).toFixed(2) }}
                    </span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label">เดือนที่ผ่านเป้า</span>
                    <span class="ind-sum__val">
                      <template v-if="indSum.target"
                        >{{ indSum.passMonths
                        }}<small>
                          / {{ indSum.dataMonths }} เดือน</small
                        ></template
                      >
                      <template v-else>–</template>
                    </span>
                    <div class="ind-sum__dots">
                      <span
                        v-for="p in indSum.points"
                        :key="p.month"
                        class="ind-sum__dot"
                        :class="`ind-sum__dot--${p.state}`"
                      >
                        <q-tooltip
                          >{{ THAI_MONTHS_FULL[p.month] }}:
                          {{
                            p.value === null ? "ไม่มีข้อมูล" : fmtPct(p.value) + "%"
                          }}</q-tooltip
                        >
                      </span>
                    </div>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      ><q-icon name="arrow_upward" size="12px" /> สูงสุด</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtPct(indSum.best!.value) }}<small>%</small></span
                    >
                    <span class="ind-sum__sub">{{
                      THAI_MONTHS_FULL[indSum.best!.month]
                    }}</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      ><q-icon name="arrow_downward" size="12px" /> ต่ำสุด</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtPct(indSum.worst!.value) }}<small>%</small></span
                    >
                    <span class="ind-sum__sub">{{
                      THAI_MONTHS_FULL[indSum.worst!.month]
                    }}</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      >เดือนล่าสุด ·
                      {{ THAI_MONTHS_SHORT[indSum.last!.month] }}</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtPct(indSum.last!.value) }}<small>%</small></span
                    >
                    <span
                      v-if="indSum.change !== null"
                      class="ind-sum__sub"
                      :class="
                        indSum.changeGood === null
                          ? ''
                          : indSum.changeGood
                            ? 'txt-pass'
                            : 'txt-fail'
                      "
                    >
                      <q-icon
                        :name="
                          indSum.change > 0
                            ? 'north_east'
                            : indSum.change < 0
                              ? 'south_east'
                              : 'east'
                        "
                        size="12px"
                      />
                      {{ indSum.change > 0 ? "+" : ""
                      }}{{ indSum.change.toFixed(2) }} จากเดือนก่อน
                    </span>
                  </div>
                </div>

                <div class="ind-sum__insight">
                  <q-icon name="lightbulb" size="18px" />
                  <span>{{ indSum.insight }}</span>
                </div>
              </template>
            </div>
          </div>
          <div class="chart-combo__pie">
            <div class="pie-heading">สัดส่วนผู้ป่วยรายเดือน</div>
            <div class="pie-body">
              <div
                v-show="monthlyPieLegend.length"
                class="panel__canvas panel__canvas--doughnut"
              >
                <canvas ref="monthlyPieRef"></canvas>
              </div>
              <div v-if="!monthlyPieLegend.length" class="hbar__empty">
                ยังไม่มีจำนวนผู้ป่วยรายเดือนในปีงบนี้
              </div>
              <div class="html-legend" :key="'ml-' + animKey">
                <div
                  v-for="(item, i) in monthlyPieLegend"
                  :key="i"
                  class="html-legend__row anim-fade-in"
                  :class="{
                    'html-legend__row--active': highlightedPieIndex === i,
                    'html-legend__row--dimmed':
                      highlightedPieIndex != null && highlightedPieIndex !== i
                  }"
                  :style="{ '--delay': i * 0.04 + 's' }"
                  @mouseenter="highlightPieSegment(i)"
                  @mouseleave="unhighlightPieSegment()"
                >
                  <span
                    class="html-legend__dot"
                    :style="{ background: item.color }"
                  ></span>
                  <span class="html-legend__name">{{ item.label }}</span>
                  <span class="html-legend__pct"
                    >{{ item.value }} ราย · {{ item.pct }}%</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ═══ KPI vs Target + Counts ═══ -->
      <div class="twin-grid">
        <!-- ตัวชี้วัดเทียบเป้า -->
        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon
                  name="flag"
                  size="20px"
                  color="teal-5"
                  class="q-mr-xs"
                />
                ตัวชี้วัดเทียบเป้าหมาย
              </div>
              <div class="panel__sub">{{ periodSubLabel }}</div>
            </div>
            <span class="tag tag--teal"
              >ผ่าน {{ passCount }}/{{ targetCount }} ที่มีเป้า</span
            >
          </div>

          <div class="hbar" :key="'kpi-' + kpiAnimKey">
            <div
              v-for="(kpi, i) in percentKpis"
              :key="kpi.code"
              class="hbar__row anim-slide-up"
              :class="{ 'hbar__row--active': selectedCode === kpi.code }"
              :style="{ '--delay': i * 0.06 + 's' }"
              @click="selectedCode = kpi.code"
            >
              <div class="hbar__rank">#{{ kpi.code }}</div>
              <div class="hbar__info">
                <div class="hbar__label-row">
                  <div class="hbar__label">{{ kpi.name }}</div>
                  <span
                    class="status-pill"
                    :class="`status-pill--${kpi.status}`"
                  >
                    <q-icon :name="statusIcon(kpi.status)" size="13px" />
                    {{ statusLabel(kpi.status) }}
                  </span>
                </div>
                <div class="hbar__track">
                  <div
                    :class="[
                      'hbar__fill',
                      fillClass(kpi.status),
                      'anim-bar-grow'
                    ]"
                    :style="{
                      width: clamp(kpi.value ?? 0) + '%',
                      '--delay': i * 0.06 + 0.15 + 's'
                    }"
                  >
                    <span v-if="(kpi.value ?? 0) > 22" class="hbar__val-inside"
                      >{{ fmtPct(kpi.value) }}%</span
                    >
                  </div>
                  <span v-if="(kpi.value ?? 0) <= 22" class="hbar__val-outside"
                    >{{ fmtPct(kpi.value) }}%</span
                  >
                  <div
                    v-if="kpi.target"
                    class="hbar__target"
                    :style="{ left: clamp(kpi.target.value) + '%' }"
                  ></div>
                </div>
                <div class="hbar__meta">
                  <span
                    >{{ fmtNum(kpi.numerator) }} /
                    {{ fmtNum(kpi.denominator) }} ราย</span
                  >
                  <span v-if="kpi.target">
                    เป้า {{ kpi.target.label }}
                    <b
                      v-if="kpi.gap !== null"
                      :class="kpi.gap >= 0 ? 'txt-pass' : 'txt-fail'"
                    >
                      ({{ kpi.gap >= 0 ? "+" : "" }}{{ kpi.gap.toFixed(2) }})
                    </b>
                  </span>
                  <span v-else>ไม่มีเป้าหมาย</span>
                </div>
              </div>
              <q-tooltip
                class="hbar-tooltip"
                anchor="top middle"
                self="bottom middle"
                :offset="[0, 8]"
              >
                <div class="hbar-tooltip__name">
                  ตัวชี้วัด {{ kpi.code }} · {{ kpi.name }}
                </div>
                <div class="hbar-tooltip__val">
                  ค่า: {{ fmtPct(kpi.value) }}%
                </div>
                <div class="hbar-tooltip__pct">
                  {{ fmtNum(kpi.numerator) }} จาก
                  {{ fmtNum(kpi.denominator) }} ราย
                </div>
              </q-tooltip>
            </div>
            <div v-if="!percentKpis.length" class="hbar__empty">ไม่มีข้อมูล</div>
          </div>
        </div>

        <!-- จำนวนรายตามรายการ -->
        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon
                  name="groups"
                  size="20px"
                  color="deep-orange-4"
                  class="q-mr-xs"
                />
                จำนวนผู้ป่วยตามรายการ
              </div>
              <div class="panel__sub">{{ periodSubLabel }}</div>
            </div>
            <span class="tag tag--coral">ราย</span>
          </div>

          <div class="hbar" :key="'cnt-' + kpiAnimKey">
            <div
              v-for="(item, i) in countBars"
              :key="item.code"
              class="hbar__row anim-slide-up"
              :class="{
                'hbar__row--active': countHighlight === i,
                'hbar__row--dimmed':
                  countHighlight != null && countHighlight !== i
              }"
              :style="{ '--delay': i * 0.05 + 's' }"
              @mouseenter="countHighlight = i"
              @mouseleave="countHighlight = null"
            >
              <div class="hbar__rank">{{ item.code }}</div>
              <div class="hbar__info">
                <div class="hbar__label">{{ item.name }}</div>
                <div class="hbar__track">
                  <div
                    class="hbar__fill hbar__fill--coral anim-bar-grow"
                    :style="{
                      width: item.pct + '%',
                      '--delay': i * 0.05 + 0.15 + 's'
                    }"
                  >
                    <span v-if="item.pct > 18" class="hbar__val-inside">{{
                      fmtNum(item.value)
                    }}</span>
                  </div>
                  <span v-if="item.pct <= 18" class="hbar__val-outside">{{
                    fmtNum(item.value)
                  }}</span>
                </div>
              </div>
            </div>
            <div v-if="!countBars.length" class="hbar__empty">ไม่มีข้อมูล</div>
          </div>
        </div>
      </div>

      <!-- ═══ Table ═══ -->
      <div class="panel q-mt-lg">
        <div class="panel__head">
          <div>
            <div class="panel__title">
              <q-icon
                :name="monthlyView === 'info' ? 'insights' : 'table_chart'"
                size="20px"
                color="indigo-5"
                class="q-mr-xs"
              />
              ข้อมูลรายเดือน
            </div>
            <div class="panel__sub">ปีงบประมาณ พ.ศ. {{ fiscalYear ?? "—" }}</div>
          </div>
          <div class="seg-group">
            <div class="seg">
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': tableMode === 'count' }"
                @click="tableMode = 'count'"
              >
                จำนวนราย
              </button>
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': tableMode === 'percent' }"
                @click="tableMode = 'percent'"
              >
                ร้อยละ
              </button>
            </div>
            <div class="seg">
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': monthlyView === 'info' }"
                @click="monthlyView = 'info'"
              >
                <q-icon name="grid_view" size="14px" /> อินโฟกราฟิก
              </button>
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': monthlyView === 'table' }"
                @click="monthlyView = 'table'"
              >
                <q-icon name="table_rows" size="14px" /> ตาราง
              </button>
            </div>
          </div>
        </div>

        <!-- ── Infographic: จำนวนราย ── -->
        <div
          v-if="monthlyView === 'info' && tableMode === 'count'"
          class="info-grid"
          :key="'ic-' + kpiAnimKey"
        >
          <div
            v-for="(r, i) in countInfo"
            :key="r.code"
            class="info-card anim-slide-up"
            :style="{ '--delay': i * 0.04 + 's', '--accent': r.color }"
          >
            <div class="info-card__top">
              <span class="info-card__code">{{ r.code }}</span>
              <div class="info-card__name">{{ r.name }}</div>
            </div>
            <div class="info-card__figure">
              <span class="info-card__big">{{ fmtNum(r.total) }}</span>
              <span class="info-card__unit">ราย</span>
              <span v-if="r.share !== null" class="info-card__share"
                >{{ r.share }}% ของผู้ป่วยทั้งหมด</span
              >
            </div>
            <div class="mini-bars">
              <div class="mini-bars__plot">
                <div
                  v-for="m in r.months"
                  :key="m.month"
                  class="mini-bars__col"
                  :class="{
                    'mini-bars__col--on': m.month === selectedMonth,
                    'mini-bars__col--peak': m.peak
                  }"
                >
                  <div
                    class="mini-bars__bar"
                    :style="{ height: m.h + '%' }"
                  ></div>
                  <q-tooltip
                    >{{ THAI_MONTHS_FULL[m.month] }}:
                    {{ m.value ?? "–" }} ราย</q-tooltip
                  >
                </div>
              </div>
              <div class="mini-bars__labels">
                <span
                  v-for="m in r.months"
                  :key="m.month"
                  :class="{ 'mini-bars__lbl--on': m.month === selectedMonth }"
                >
                  {{ THAI_MONTHS_SHORT[m.month] }}
                </span>
              </div>
            </div>
            <div class="info-card__foot">
              <template v-if="r.peakMonth">
                <q-icon name="trending_up" size="14px" /> สูงสุด
                {{ THAI_MONTHS_FULL[r.peakMonth] }} · {{ r.peakVal }} ราย
              </template>
              <template v-else>ยังไม่มีผู้ป่วยในปีงบนี้</template>
            </div>
          </div>
          <div v-if="!countInfo.length" class="hbar__empty">ไม่มีข้อมูล</div>
        </div>

        <!-- ── Infographic: ร้อยละ ── -->
        <div
          v-else-if="monthlyView === 'info'"
          class="info-grid"
          :key="'ip-' + kpiAnimKey"
        >
          <div
            v-for="(ind, i) in percentInfo"
            :key="ind.code"
            class="info-card anim-slide-up"
            :class="[
              'info-card--click',
              { 'info-card--active': selectedCode === ind.code }
            ]"
            :style="{
              '--delay': i * 0.05 + 's',
              '--accent': ringColor(ind.status)
            }"
            @click="selectedCode = ind.code"
          >
            <div class="info-card__top">
              <span class="info-card__code">{{ ind.code }}</span>
              <div class="info-card__name">{{ ind.name }}</div>
            </div>
            <div class="info-ring-row">
              <div class="info-ring" :style="{ '--p': clamp(ind.value ?? 0) }">
                <div class="info-ring__inner">
                  <span class="info-ring__val">{{ fmtPct(ind.value) }}</span>
                  <span v-if="ind.value !== null" class="info-ring__pct"
                    >%</span
                  >
                </div>
              </div>
              <div class="info-ring-meta">
                <span class="status-pill" :class="`status-pill--${ind.status}`">
                  <q-icon :name="statusIcon(ind.status)" size="13px" />
                  {{ statusLabel(ind.status) }}
                </span>
                <div class="info-ring-meta__line">
                  {{ ind.target ? `เป้า ${ind.target.label}` : "ไม่มีเป้าหมาย" }}
                </div>
                <div
                  v-if="ind.target && ind.dataMonths"
                  class="info-ring-meta__line"
                >
                  ผ่านเป้า <b class="txt-pass">{{ ind.passMonths }}</b> /
                  {{ ind.dataMonths }} เดือน
                </div>
              </div>
            </div>
            <div class="mini-bars">
              <div class="mini-bars__plot">
                <div
                  v-if="ind.target"
                  class="mini-bars__target"
                  :style="{ bottom: clamp(ind.target.value) + '%' }"
                ></div>
                <div
                  v-for="m in ind.months"
                  :key="m.month"
                  class="mini-bars__col"
                  :class="[
                    `mini-bars__col--${m.state}`,
                    { 'mini-bars__col--on': m.month === selectedMonth }
                  ]"
                >
                  <div
                    class="mini-bars__bar"
                    :style="{ height: m.h + '%' }"
                  ></div>
                  <q-tooltip>
                    {{ THAI_MONTHS_FULL[m.month] }}:
                    {{ m.value === null ? "ไม่มีข้อมูล" : fmtPct(m.value) + "%" }}
                  </q-tooltip>
                </div>
              </div>
              <div class="mini-bars__labels">
                <span
                  v-for="m in ind.months"
                  :key="m.month"
                  :class="{ 'mini-bars__lbl--on': m.month === selectedMonth }"
                >
                  {{ THAI_MONTHS_SHORT[m.month] }}
                </span>
              </div>
            </div>
          </div>
          <div v-if="!percentInfo.length" class="hbar__empty">ไม่มีข้อมูล</div>
        </div>

        <div v-else class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th class="data-table__sticky">รายการ</th>
                <th
                  v-for="m in FISCAL_MONTH_ORDER"
                  :key="m"
                  :class="{ 'data-table__on': m === selectedMonth }"
                >
                  {{ THAI_MONTHS_SHORT[m] }}
                </th>
                <th>รวม</th>
              </tr>
            </thead>
            <tbody v-if="tableMode === 'count'">
              <tr v-for="r in counts?.rows ?? []" :key="r.code">
                <td class="data-table__sticky">
                  <span class="data-table__code">{{ r.code }}</span>{{ r.name }}
                </td>
                <td
                  v-for="m in r.months"
                  :key="m.month"
                  :class="{
                    'data-table__on': m.month === selectedMonth,
                    'data-table__null': m.value === null
                  }"
                >
                  {{ m.value ?? "–" }}
                </td>
                <td class="data-table__total">{{ r.total ?? "–" }}</td>
              </tr>
            </tbody>
            <tbody v-else>
              <tr v-for="ind in monthly?.indicators ?? []" :key="ind.code">
                <td class="data-table__sticky">
                  <span class="data-table__code">{{ ind.code }}</span
                  >{{ ind.name }}
                </td>
                <td
                  v-for="m in monthly?.months ?? []"
                  :key="m.month"
                  :class="[
                    {
                      'data-table__on': m.month === selectedMonth,
                      'data-table__null': m.values[ind.code] === null
                    },
                    cellClass(ind, m.values[ind.code])
                  ]"
                >
                  {{
                    m.values[ind.code] === null
                      ? "–"
                      : fmtVal(m.values[ind.code])
                  }}
                </td>
                <td class="data-table__total">{{ yearValue(ind.code) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- ข้อสังเกตจากชีต -->
      <q-expansion-item
        v-if="currentYear?.warnings?.length"
        class="panel panel--flat"
        icon="warning_amber"
        :label="`ข้อสังเกตจากข้อมูลในชีต (${currentYear.warnings.length})`"
      >
        <ul class="warn-list">
          <li v-for="w in currentYear.warnings" :key="w">{{ w }}</li>
        </ul>
      </q-expansion-item>
    </div>

    <div class="dash-footer">
      <q-icon name="update" size="14px" />
      อัปเดตล่าสุด {{ lastUpdated || "—" }} · ร้อยละคำนวณจากจำนวนรายในชีต
    </div>
  </q-page>
</template>

<script setup lang="ts">
import {
  ref,
  computed,
  onMounted,
  onUnmounted,
  nextTick,
  watch,
  type Ref
} from "vue";
import {
  Chart,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
  Title,
  DoughnutController,
  ArcElement,
  LineController,
  LineElement,
  PointElement,
  Filler
} from "chart.js";

Chart.register(
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
  Title,
  DoughnutController,
  ArcElement,
  LineController,
  LineElement,
  PointElement,
  Filler
);

/* ════════════════════════════════════════════════
   API
   - API_BASE = '/api/v1' → ผ่าน proxy ใน quasar.config ไปที่ backend
   - ENDPOINT ต้องตรงกับ @Controller(...) ฝั่ง backend
   ════════════════════════════════════════════════ */

const API_BASE = "/api/v1";
const ENDPOINT = "/dashboard";

async function apiGet<T>(
  path: string,
  params: Record<string, number | null | undefined> = {}
): Promise<T> {
  const qs = new URLSearchParams();
  Object.entries(params).forEach(([k, v]) => v != null && qs.set(k, String(v)));
  const url = `${API_BASE}${ENDPOINT}/${path}${qs.toString() ? `?${qs}` : ""}`;
  let res: Response;
  try {
    res = await fetch(url);
  } catch {
    throw new Error(
      `เชื่อมต่อ ${url} ไม่ได้ — ตรวจว่า backend รันอยู่ และ proxy ใน quasar.config ถูกต้อง`
    );
  }
  if (res.status === 404)
    throw new Error(
      `ไม่พบ ${url} (404) — ตรวจว่า ENDPOINT ตรงกับ @Controller(...) ของ backend`
    );
  if (res.status >= 500 && res.status !== 503)
    throw new Error(
      `backend ตอบ ${res.status} ที่ ${url} — ดู error ใน terminal ของ backend`
    );
  // ได้ HTML แทน JSON = request ไม่ถึง backend (proxy/rewrites ผิด หรือ backend ไม่ได้รัน)
  const ct = res.headers.get("content-type") ?? "";
  if (!ct.includes("application/json")) {
    throw new Error(
      `${url} ไม่ได้ตอบเป็น JSON (ได้ ${ct || "ไม่ระบุชนิด"}) — request ไม่ถึง backend: ` +
        `ตอน dev ตรวจ proxy ใน quasar.config / ตอน deploy ตรวจ rewrites ใน frontend/vercel.json`
    );
  }
  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    const msg = Array.isArray(body.message)
      ? body.message.join(", ")
      : body.message;
    throw new Error(msg || `เรียก API ไม่สำเร็จ (${res.status})`);
  }
  return res.json() as Promise<T>;
}

/* ════════════════════════════════════════════════
   Types (ตรงกับ response ของ backend)
   ════════════════════════════════════════════════ */

type Status = "pass" | "fail" | "no-target" | "no-data";

interface Target {
  operator: string;
  value: number;
  label: string;
}

interface IndicatorValue {
  code: string;
  name: string;
  type: "percent" | "count";
  unit: string;
  target: Target | null;
  numerator: number | null;
  denominator: number | null;
  value: number | null;
  gap: number | null;
  status: Status;
}

interface YearInfo {
  fiscalYear: number;
  fiscalYearCE: number;
  month: number | null;
  sheetName: string;
  title: string;
  hospital: string | null;
}

interface FiscalYearItem {
  fiscalYear: number;
  fiscalYearCE: number;
  sheetName: string;
  title: string;
  monthsWithData: number[];
  indicators: { code: string; name: string; type: string }[];
  warnings: string[];
}

/** ภาพรวมทั้งหมด สำหรับการ์ดด้านบน (ไม่มีเงื่อนไขปี/เดือน) */
interface OverviewRes {
  fiscalYears: number[];
  monthsWithData: number;
  totalMonths: number;
  indicators: IndicatorValue[];
}

interface SummaryRes extends YearInfo {
  monthsWithData: number;
  indicators: IndicatorValue[];
}

interface MonthlyIndicatorDef {
  code: string;
  name: string;
  type: "percent" | "count";
  target: Target | null;
}

interface MonthlyRes extends YearInfo {
  indicators: MonthlyIndicatorDef[];
  months: {
    month: number;
    label: string;
    fullLabel: string;
    yearBE: number;
    hasData: boolean;
    values: Record<string, number | null>;
  }[];
}

interface CountRow {
  code: string;
  name: string;
  total: number | null;
  months: { month: number; label: string; value: number | null }[];
}

interface CountRes extends YearInfo {
  rows: CountRow[];
}

interface LegendItem {
  label: string;
  color: string;
  pct: string;
  value: number;
}

/* ════════════════════════════════════════════════
   Constants
   ════════════════════════════════════════════════ */

const THAI_MONTHS_SHORT = [
  "",
  "ม.ค.",
  "ก.พ.",
  "มี.ค.",
  "เม.ย.",
  "พ.ค.",
  "มิ.ย.",
  "ก.ค.",
  "ส.ค.",
  "ก.ย.",
  "ต.ค.",
  "พ.ย.",
  "ธ.ค."
] as const;
const THAI_MONTHS_FULL = [
  "",
  "มกราคม",
  "กุมภาพันธ์",
  "มีนาคม",
  "เมษายน",
  "พฤษภาคม",
  "มิถุนายน",
  "กรกฎาคม",
  "สิงหาคม",
  "กันยายน",
  "ตุลาคม",
  "พฤศจิกายน",
  "ธันวาคม"
] as const;
const FISCAL_MONTH_ORDER = [10, 11, 12, 1, 2, 3, 4, 5, 6, 7, 8, 9] as const;

const PALETTE_TEAL = [
  "#0D9488",
  "#14B8A6",
  "#2DD4BF",
  "#5EEAD4",
  "#99F6E4",
  "#0F766E",
  "#115E59",
  "#0EA5A0",
  "#3BC9C0",
  "#7EE0D8",
  "#134E4A",
  "#A7F3E8"
] as const;

const CHART_FONT = {
  family: "'Sarabun','Inter',sans-serif",
  size: 12
} as const;
const GRID_COLOR = "rgba(0,0,0,0.04)";
const TICK_COLOR = "rgba(0,0,0,0.5)";
const TOOLTIP_BG = "rgba(27,37,89,0.95)";

/* ── สีตามผลเทียบเป้า ── */
const COLOR = {
  pass: "#10B981",
  passFill: "rgba(16, 185, 129, 0.16)",
  fail: "#EF4444",
  failFill: "rgba(239, 68, 68, 0.14)",
  none: "#4361EE",
  noneFill: "rgba(67, 97, 238, 0.14)"
} as const;

/* ════════════════════════════════════════════════
   Formatting helpers
   ════════════════════════════════════════════════ */

const fmtNum = (v: number | null | undefined) =>
  v == null ? "–" : Math.round(v).toLocaleString("th-TH");
const fmtPct = (v: number | null | undefined) =>
  v == null ? "–" : v.toFixed(2);
const fmtVal = (v: number | null | undefined) =>
  v == null ? "–" : Number.isInteger(v) ? String(v) : v.toFixed(2);
const clamp = (v: number) => Math.max(0, Math.min(100, v));

function isMobile(): boolean {
  return typeof window !== "undefined" && window.innerWidth <= 599;
}

function meets(value: number, t: Target): boolean {
  switch (t.operator) {
    case "<=":
      return value <= t.value;
    case "<":
      return value < t.value;
    case ">":
      return value > t.value;
    case "=":
      return value === t.value;
    default:
      return value >= t.value;
  }
}

/** สีเส้น/จุดตามว่าผ่านเป้าหรือไม่ */
function targetColor(v: number | null, t: Target | null | undefined) {
  if (v == null || !t) return { line: COLOR.none, fill: COLOR.noneFill };
  return meets(v, t)
    ? { line: COLOR.pass, fill: COLOR.passFill }
    : { line: COLOR.fail, fill: COLOR.failFill };
}

function statusLabel(s: Status): string {
  return {
    pass: "ผ่านเป้า",
    fail: "ต่ำกว่าเป้า",
    "no-target": "ไม่มีเป้า",
    "no-data": "ไม่มีข้อมูล"
  }[s];
}
function statusIcon(s: Status): string {
  return {
    pass: "check_circle",
    fail: "cancel",
    "no-target": "remove_circle_outline",
    "no-data": "help_outline"
  }[s];
}
function fillClass(s: Status): string {
  return s === "pass"
    ? "hbar__fill--pass"
    : s === "fail"
      ? "hbar__fill--fail"
      : "hbar__fill--indigo";
}
function cellClass(ind: MonthlyIndicatorDef, v: number | null): string {
  if (v === null || !ind.target || ind.type !== "percent") return "";
  return meets(v, ind.target) ? "txt-pass" : "txt-fail";
}

function buildLegendItems(
  labels: string[],
  values: number[],
  palette: readonly string[]
): LegendItem[] {
  const total = values.reduce((a, b) => a + b, 0);
  return labels.map((label, i) => ({
    label,
    color: palette[i % palette.length] ?? "#999999",
    pct:
      total > 0 ? Math.round(((values[i] ?? 0) / total) * 100).toString() : "0",
    value: Math.round(values[i] ?? 0)
  }));
}

function updateTimestamp(): void {
  lastUpdated.value = new Date().toLocaleString("th-TH", {
    hour: "2-digit",
    minute: "2-digit",
    day: "2-digit",
    month: "short",
    year: "numeric"
  });
}

/* ════════════════════════════════════════════════
   Reactive state
   ════════════════════════════════════════════════ */

const loading = ref(false);
const loadingYears = ref(false);
const errorMsg = ref<string | null>(null);
const lastUpdated = ref("");

const years = ref<FiscalYearItem[]>([]);
/** ปีงบ พ.ศ. (ตามชื่อชีต) */
const fiscalYear = ref<number | null>(null);
const selectedMonth = ref<number | null>(null);

const summary = ref<SummaryRes | null>(null);
/** การ์ดด้านบน — รวมทุกปีงบ ไม่ขึ้นกับตัวกรอง */
const overview = ref<OverviewRes | null>(null);
/** ค่าทั้งปีงบ (คอลัมน์ "รวม" ในตาราง ไม่ขึ้นกับเดือนที่เลือก) */
const yearSummary = ref<SummaryRes | null>(null);
const monthly = ref<MonthlyRes | null>(null);
const counts = ref<CountRes | null>(null);

const selectedCode = ref<string | null>(null);
const tableMode = ref<"count" | "percent">("count");
/** มุมมองข้อมูลรายเดือน: อินโฟกราฟิก หรือ ตาราง */
const monthlyView = ref<"info" | "table">("info");

const animKey = ref(0);
const kpiAnimKey = ref(0);
const highlightedPieIndex = ref<number | null>(null);
const countHighlight = ref<number | null>(null);

const monthlyChartRef = ref<HTMLCanvasElement | null>(null);
const monthlyPieRef = ref<HTMLCanvasElement | null>(null);
const monthlyPieLegend = ref<LegendItem[]>([]);

/* ════════════════════════════════════════════════
   Animated count-up
   ════════════════════════════════════════════════ */

function useCountUp(source: Ref<number>, opts: { duration?: number } = {}) {
  const { duration = 1200 } = opts;
  const display = ref(0);
  const isAnimating = ref(false);
  let raf = 0;

  const easeOutExpo = (t: number) => (t >= 1 ? 1 : 1 - Math.pow(2, -10 * t));

  watch(
    source,
    (to, from) => {
      const start = from ?? 0;
      const delta = to - start;
      if (delta === 0) {
        display.value = to;
        return;
      }
      cancelAnimationFrame(raf);
      isAnimating.value = true;
      const t0 = performance.now();
      function tick(now: number) {
        const progress = Math.min((now - t0) / duration, 1);
        display.value = Math.round(start + delta * easeOutExpo(progress));
        if (progress < 1) raf = requestAnimationFrame(tick);
        else {
          display.value = to;
          isAnimating.value = false;
        }
      }
      raf = requestAnimationFrame(tick);
    },
    { immediate: true }
  );

  onUnmounted(() => cancelAnimationFrame(raf));
  const formatted = computed(() => display.value.toLocaleString("th-TH"));
  return { formatted, isAnimating };
}

/* ════════════════════════════════════════════════
   Derived
   ════════════════════════════════════════════════ */

const sheetTitle = computed(() => summary.value?.title || "ตัวชี้วัดผู้ป่วย Stroke");
const hospital = computed(() => summary.value?.hospital ?? null);
const currentYear = computed(
  () => years.value.find(y => y.fiscalYear === fiscalYear.value) ?? null
);

const percentKpis = computed(
  () => summary.value?.indicators.filter(i => i.type === "percent") ?? []
);
const percentIndicators = computed(
  () => monthly.value?.indicators.filter(i => i.type === "percent") ?? []
);
const selectedIndicator = computed(
  () =>
    monthly.value?.indicators.find(i => i.code === selectedCode.value) ?? null
);

const targetCount = computed(
  () => summary.value?.indicators.filter(i => i.target).length ?? 0
);
const passCount = computed(
  () => summary.value?.indicators.filter(i => i.status === "pass").length ?? 0
);

/** แถวจำนวนผู้ป่วยทั้งหมด = ตัวหารของตัวชี้วัดร้อยละตัวแรก */
const patientRow = computed<CountRow | null>(() => {
  const first = percentKpis.value[0];
  const rows = counts.value?.rows ?? [];
  return (
    rows.find(r => /ทั้งหมด/.test(r.name)) ??
    rows.find(r => first && r.total === first.denominator) ??
    null
  );
});

const periodSubLabel = computed(() =>
  selectedMonth.value
    ? `${THAI_MONTHS_FULL[selectedMonth.value]} · ปีงบ ${fiscalYear.value ?? ""}`
    : `ทุกเดือน · ปีงบ ${fiscalYear.value ?? ""}`
);

/** แถบจำนวนรายของแต่ละรายการ ตามช่วงที่เลือก */
const countBars = computed(() => {
  const rows = counts.value?.rows ?? [];
  const items = rows.map(r => {
    const value = selectedMonth.value
      ? (r.months.find(m => m.month === selectedMonth.value)?.value ?? 0)
      : (r.total ?? 0);
    return { code: r.code, name: r.name, value };
  });
  const max = Math.max(1, ...items.map(i => i.value));
  return items.map(i => ({ ...i, pct: (i.value / max) * 100 }));
});

/* ── Infographic: ข้อมูลรายเดือน ── */

const INFO_COLORS = [
  "#4361EE",
  "#0D9488",
  "#7B2FF7",
  "#E86D3A",
  "#10B981",
  "#EC4899",
  "#0EA5E9",
  "#F59E0B",
  "#6366F1",
  "#14B8A6"
] as const;

type BarState = "pass" | "fail" | "neutral" | "none";

function ringColor(s: Status): string {
  return s === "pass"
    ? COLOR.pass
    : s === "fail"
      ? COLOR.fail
      : s === "no-target"
        ? COLOR.none
        : "#A0AEC0";
}

/** การ์ดจำนวนราย: ยอดรวม + กราฟแท่งจิ๋ว 12 เดือน + เดือนที่สูงสุด */
const countInfo = computed(() => {
  const rows = counts.value?.rows ?? [];
  const base = patientRow.value;
  return rows.map((r, i) => {
    const ordered = FISCAL_MONTH_ORDER.map(mm => ({
      month: mm as number,
      value: r.months.find(x => x.month === mm)?.value ?? null
    }));
    const vals = ordered.map(x => x.value ?? 0);
    const peakVal = Math.max(0, ...vals);
    const max = Math.max(1, peakVal);
    const peakIdx = peakVal > 0 ? vals.indexOf(peakVal) : -1;
    const share =
      base?.total &&
      r.total != null &&
      r.code !== base.code &&
      r.total !== base.total
        ? Math.round((r.total / base.total) * 100)
        : null;
    return {
      code: r.code,
      name: r.name,
      total: r.total,
      color: INFO_COLORS[i % INFO_COLORS.length]!,
      share,
      peakVal,
      peakMonth: peakIdx >= 0 ? ordered[peakIdx]!.month : null,
      months: ordered.map((x, idx) => ({
        ...x,
        h: ((x.value ?? 0) / max) * 100,
        peak: idx === peakIdx
      }))
    };
  });
});

/** การ์ดร้อยละ: วงแหวนค่าทั้งปี + แท่งรายเดือนสีตามผ่าน/ไม่ผ่านเป้า */
const percentInfo = computed(() => {
  const m = monthly.value;
  if (!m) return [];
  return m.indicators
    .filter(ind => ind.type === "percent")
    .map(ind => {
      const yi = yearSummary.value?.indicators.find(x => x.code === ind.code);
      const months = FISCAL_MONTH_ORDER.map(mm => {
        const v = m.months.find(x => x.month === mm)?.values[ind.code] ?? null;
        const state: BarState =
          v == null
            ? "none"
            : !ind.target
              ? "neutral"
              : meets(v, ind.target)
                ? "pass"
                : "fail";
        return {
          month: mm as number,
          value: v,
          h: v == null ? 0 : clamp(v),
          state
        };
      });
      return {
        code: ind.code,
        name: ind.name,
        target: ind.target,
        value: yi?.value ?? null,
        status: (yi?.status ?? "no-data") as Status,
        passMonths: months.filter(x => x.state === "pass").length,
        dataMonths: months.filter(x => x.value != null).length,
        months
      };
    });
});

/* ── สรุปตัวชี้วัดที่เลือก (ใต้กราฟเส้น) ── */

const indSum = computed(() => {
  const ind = selectedIndicator.value;
  const m = monthly.value;
  if (!ind || !m) return null;

  const yi =
    yearSummary.value?.indicators.find(x => x.code === ind.code) ?? null;
  const target = ind.target;
  const lowerBetter =
    !!target && (target.operator === "<" || target.operator === "<=");

  const points = FISCAL_MONTH_ORDER.map(mm => {
    const v = m.months.find(x => x.month === mm)?.values[ind.code] ?? null;
    const state: BarState =
      v == null
        ? "none"
        : !target
          ? "neutral"
          : meets(v, target)
            ? "pass"
            : "fail";
    return { month: mm as number, value: v, state };
  });
  const data = points.filter(
    (p): p is typeof p & { value: number } => p.value != null
  );

  const base = {
    code: ind.code,
    target,
    value: yi?.value ?? null,
    status: (yi?.status ?? "no-data") as Status,
    numerator: yi?.numerator ?? null,
    denominator: yi?.denominator ?? null,
    gap: yi?.gap ?? null,
    points
  };
  if (!data.length) {
    return {
      ...base,
      empty: true,
      passMonths: 0,
      dataMonths: 0,
      best: null,
      worst: null,
      last: null,
      change: null,
      changeGood: null,
      insight: ""
    };
  }

  // "ดีที่สุด" ขึ้นกับทิศของเป้า (เป้า ≤ แปลว่ายิ่งต่ำยิ่งดี)
  const better = (a: number, b: number) => (lowerBetter ? a < b : a > b);
  const best = data.reduce((a, b) => (better(b.value, a.value) ? b : a));
  const worst = data.reduce((a, b) => (better(a.value, b.value) ? b : a));
  const last = data[data.length - 1]!;
  const prev = data.length > 1 ? data[data.length - 2]! : null;
  const change = prev ? last.value - prev.value : null;
  const changeGood =
    change === null || change === 0 || !target
      ? null
      : lowerBetter
        ? change < 0
        : change > 0;

  const passMonths = points.filter(p => p.state === "pass").length;
  const dataMonths = data.length;

  // แนวโน้ม: ค่าเฉลี่ย 3 เดือนหลัง เทียบ 3 เดือนแรก
  const k = Math.min(3, Math.floor(dataMonths / 2));
  const avg = (arr: { value: number }[]) =>
    arr.reduce((s, p) => s + p.value, 0) / arr.length;
  const diff = k > 0 ? avg(data.slice(-k)) - avg(data.slice(0, k)) : 0;
  const trend =
    k === 0 || Math.abs(diff) < 5 ? "ค่อนข้างคงที่" : diff > 0 ? "เพิ่มขึ้น" : "ลดลง";

  const mName = (p: { month: number }) => THAI_MONTHS_FULL[p.month];
  const parts: string[] = [];
  if (base.value != null) {
    let s = `ทั้งปีงบได้ ${fmtPct(base.value)}%`;
    if (target) {
      s +=
        base.status === "pass"
          ? ` ผ่านเป้า ${target.label}`
          : ` ต่ำกว่าเป้า ${target.label}`;
      if (base.gap != null)
        s += ` (${base.gap >= 0 ? "+" : ""}${base.gap.toFixed(2)})`;
    }
    parts.push(s);
  }
  if (target) {
    if (passMonths === 0)
      parts.push(`ยังไม่มีเดือนไหนผ่านเป้า จาก ${dataMonths} เดือนที่มีข้อมูล`);
    else if (passMonths === dataMonths)
      parts.push(`ผ่านเป้าครบทั้ง ${dataMonths} เดือน`);
    else {
      const passList = points
        .filter(p => p.state === "pass")
        .map(p => THAI_MONTHS_SHORT[p.month])
        .join(", ");
      parts.push(`ผ่านเป้า ${passMonths} จาก ${dataMonths} เดือน (${passList})`);
    }
  }
  if (dataMonths > 1) {
    parts.push(
      `ดีที่สุด${mName(best)} ${fmtPct(best.value)}% · แย่ที่สุด${mName(worst)} ${fmtPct(worst.value)}%`
    );
    if (k > 0) parts.push(`ช่วงท้ายปีงบแนวโน้ม${trend}เมื่อเทียบกับช่วงต้น`);
  }

  return {
    ...base,
    empty: false,
    passMonths,
    dataMonths,
    best,
    worst,
    last,
    change,
    changeGood,
    insight: parts.join(" · ")
  };
});

/* ── ตัวเลขบนการ์ด (จาก overview — ไม่มีเงื่อนไขปี/เดือน) ── */
const ovPercent = computed(
  () => overview.value?.indicators.filter(i => i.type === "percent") ?? []
);
const ovCount = computed(
  () => overview.value?.indicators.filter(i => i.type === "count") ?? []
);
const ovTargetCount = computed(
  () => overview.value?.indicators.filter(i => i.target).length ?? 0
);
const ovNoTargetCount = computed(
  () => ovPercent.value.filter(i => !i.target).length
);
const ovYearsLabel = computed(() => {
  const ys = overview.value?.fiscalYears ?? [];
  if (!ys.length) return "";
  return ys.length === 1
    ? `ปีงบ ${ys[0]}`
    : `ปีงบ ${ys[0]}–${ys[ys.length - 1]}`;
});

const totalPatients = ref(0);
const passNum = ref(0);
const monthsNum = ref(0);
const countNum = ref(0);
const animPatients = useCountUp(totalPatients, { duration: 1400 });
const animPass = useCountUp(passNum, { duration: 900 });
const animMonths = useCountUp(monthsNum, { duration: 900 });
const animCount = useCountUp(countNum, { duration: 1600 });

watch(overview, o => {
  totalPatients.value = ovPercent.value[0]?.denominator ?? 0;
  passNum.value = o?.indicators.filter(i => i.status === "pass").length ?? 0;
  monthsNum.value = o?.monthsWithData ?? 0;
  countNum.value = ovCount.value[0]?.value ?? 0;
});

const summaryCards = computed(() => {
  const cards = [
    {
      key: "patients",
      icon: "personal_injury",
      label: "ผู้ป่วยทั้งหมด",
      display: animPatients.formatted.value,
      unit: "ราย",
      hint: ovYearsLabel.value,
      color: "#4361EE",
      iconBg: "rgba(67,97,238,0.12)",
      animating: animPatients.isAnimating.value
    },
    {
      key: "pass",
      icon: "verified",
      label: "ตัวชี้วัดที่ผ่านเป้า",
      display: animPass.formatted.value,
      unit: `/ ${ovTargetCount.value} ตัวที่มีเป้า`,
      hint: ovNoTargetCount.value
        ? `ทั้งหมด ${ovPercent.value.length} ตัวชี้วัด · ไม่มีเป้า ${ovNoTargetCount.value} ตัว`
        : `ทั้งหมด ${ovPercent.value.length} ตัวชี้วัด`,
      color: "#10B981",
      iconBg: "rgba(16,185,129,0.12)",
      animating: animPass.isAnimating.value
    },
    {
      key: "months",
      icon: "event_available",
      label: "เดือนที่มีข้อมูล",
      display: animMonths.formatted.value,
      unit: `/ ${overview.value?.totalMonths ?? 0} เดือน`,
      hint: ovYearsLabel.value,
      color: "#7B2FF7",
      iconBg: "rgba(123,47,247,0.12)",
      animating: animMonths.isAnimating.value
    }
  ];
  const c = ovCount.value[0];
  if (c) {
    cards.push({
      key: "count",
      icon: "medication",
      label: c.name,
      display: animCount.formatted.value,
      unit: "ราย",
      hint: ovYearsLabel.value,
      color: "#E86D3A",
      iconBg: "rgba(232,109,58,0.12)",
      animating: animCount.isAnimating.value
    });
  }
  return cards;
});

/* ════════════════════════════════════════════════
   Filter options (จาก API — ไม่ hard code ปี)
   ════════════════════════════════════════════════ */

const fiscalYearOptions = computed(() =>
  [...years.value].reverse().map(y => ({
    label: `พ.ศ. ${y.fiscalYear} (ต.ค. ${y.fiscalYear - 1} – ก.ย. ${y.fiscalYear})${y.monthsWithData.length ? "" : " · ยังไม่มีข้อมูล"}`,
    value: y.fiscalYear
  }))
);

const monthOptions = computed(() =>
  FISCAL_MONTH_ORDER.map(m => ({
    label: `${THAI_MONTHS_FULL[m]}${currentYear.value && !currentYear.value.monthsWithData.includes(m) ? " · ไม่มีข้อมูล" : ""}`,
    value: m
  }))
);

/* ════════════════════════════════════════════════
   พิมพ์ค้นหาในตัวกรอง
   - ปีงบ: พิมพ์ 2569, 69, 2026 หรือ ต.ค. 2568 ก็ได้
   - เดือน: พิมพ์ มกรา, ม.ค., มค, 1 หรือ jan ก็ได้
   ════════════════════════════════════════════════ */

const EN_MONTHS = [
  "",
  "jan",
  "feb",
  "mar",
  "apr",
  "may",
  "jun",
  "jul",
  "aug",
  "sep",
  "oct",
  "nov",
  "dec"
];

/** ตัดจุด/ช่องว่าง และทำเป็นตัวพิมพ์เล็ก เพื่อให้ "ม.ค." กับ "มค" ค้นเจอเหมือนกัน */
const normalizeSearch = (s: string) => s.replace(/[.\s]/g, "").toLowerCase();

const fiscalYearSearch = ref("");
const monthSearch = ref("");

const filteredFiscalYearOptions = computed(() => {
  const needle = normalizeSearch(fiscalYearSearch.value);
  if (!needle) return fiscalYearOptions.value;
  return fiscalYearOptions.value.filter(o => {
    const ce = o.value - 543;
    return normalizeSearch(`${o.label} ${o.value} ${ce}`).includes(needle);
  });
});

const filteredMonthOptions = computed(() => {
  const needle = normalizeSearch(monthSearch.value);
  if (!needle) return monthOptions.value;
  return monthOptions.value.filter(o => {
    const m = o.value;
    const keys = [THAI_MONTHS_FULL[m], THAI_MONTHS_SHORT[m], EN_MONTHS[m]].map(
      k => normalizeSearch(k ?? "")
    );
    return keys.some(k => k.includes(needle)) || String(m) === needle;
  });
});

function filterFiscalYear(val: string, update: (fn: () => void) => void): void {
  update(() => (fiscalYearSearch.value = val ?? ""));
}

function filterMonth(val: string, update: (fn: () => void) => void): void {
  update(() => (monthSearch.value = val ?? ""));
}

/* ════════════════════════════════════════════════
   API
   ════════════════════════════════════════════════ */

async function fetchYears(): Promise<void> {
  loadingYears.value = true;
  try {
    years.value = await apiGet<FiscalYearItem[]>("fiscalYears");
    if (fiscalYear.value == null) {
      // ค่าเริ่มต้น = ปีงบล่าสุดที่มีข้อมูล
      const withData = [...years.value]
        .reverse()
        .find(y => y.monthsWithData.length);
      fiscalYear.value =
        withData?.fiscalYear ??
        years.value[years.value.length - 1]?.fiscalYear ??
        null;
    }
  } finally {
    loadingYears.value = false;
  }
}

/** การ์ดภาพรวม — ไม่ส่งปี/เดือน (ไม่มี where) */
async function fetchOverview(): Promise<void> {
  overview.value = await apiGet<OverviewRes>("overview");
}

async function fetchSummary(): Promise<void> {
  summary.value = await apiGet<SummaryRes>("summary", {
    financialYear: fiscalYear.value,
    month: selectedMonth.value
  });
}

async function fetchAll(): Promise<void> {
  if (loading.value) return;
  loading.value = true;
  errorMsg.value = null;
  try {
    if (!years.value.length) await fetchYears();
    if (!overview.value) await fetchOverview();
    if (fiscalYear.value == null) return;

    const params = { financialYear: fiscalYear.value };
    const [, m, c, ys] = await Promise.all([
      fetchSummary(),
      apiGet<MonthlyRes>("MonthlyIndicator", params),
      apiGet<CountRes>("MonthlyCount", params),
      selectedMonth.value
        ? apiGet<SummaryRes>("summary", params)
        : Promise.resolve(null)
    ]);
    monthly.value = m;
    counts.value = c;
    yearSummary.value = ys ?? summary.value;

    if (
      !selectedCode.value ||
      !m.indicators.some(i => i.code === selectedCode.value)
    ) {
      selectedCode.value =
        m.indicators.find(i => i.type === "percent")?.code ??
        m.indicators[0]?.code ??
        null;
    }

    updateTimestamp();
    animKey.value++;
    kpiAnimKey.value++;
    await nextTick();
    renderMonthlyLineChart();
    renderMonthlyPie();
  } catch (e) {
    errorMsg.value = (e as Error).message;
    console.error("[StrokeDashboard] fetchAll:", e);
  } finally {
    loading.value = false;
  }
}

/** เปลี่ยนเดือน → โหลดเฉพาะ summary (กราฟรายเดือนเหมือนเดิม แค่ไฮไลต์เดือน) */
async function fetchMonthOnly(): Promise<void> {
  try {
    errorMsg.value = null;
    await fetchSummary();
    updateTimestamp();
    kpiAnimKey.value++;
    renderMonthlyLineChart(false);
  } catch (e) {
    errorMsg.value = (e as Error).message;
  }
}

function yearValue(code: string): string {
  const v = yearSummary.value?.indicators.find(i => i.code === code)?.value;
  return v == null ? "–" : fmtVal(v);
}

/* ════════════════════════════════════════════════
   Chart instance registry
   ════════════════════════════════════════════════ */

const charts = new Map<string, Chart>();

function destroyChart(key: string): void {
  charts.get(key)?.destroy();
  charts.delete(key);
}

function destroyAllCharts(): void {
  for (const chart of charts.values()) chart.destroy();
  charts.clear();
}

function resizeAllCharts(): void {
  for (const chart of charts.values()) chart.resize();
}

/* ── Cross highlight: legend ↔ doughnut ── */
function highlightPieSegment(index: number): void {
  highlightedPieIndex.value = index;
  const chart = charts.get("monthlyPie");
  if (!chart) return;
  chart.setActiveElements([{ datasetIndex: 0, index }]);
  chart.tooltip?.setActiveElements([{ datasetIndex: 0, index }], {
    x: 0,
    y: 0
  });
  chart.update("none");
}

function unhighlightPieSegment(): void {
  highlightedPieIndex.value = null;
  const chart = charts.get("monthlyPie");
  if (!chart) return;
  chart.setActiveElements([]);
  chart.tooltip?.setActiveElements([], { x: 0, y: 0 });
  chart.update("none");
}

/* ════════════════════════════════════════════════
   Chart.js plugins: line reveal + crosshair, doughnut reveal, target line, month band
   ════════════════════════════════════════════════ */

const lineRevealPlugin = {
  id: "lineReveal",
  beforeDraw(chart: Chart) {
    const meta = (chart as any).__reveal;
    if (!meta || meta.progress >= 1) return;
    const { ctx, chartArea } = chart;
    const revealX =
      chartArea.left + (chartArea.right - chartArea.left) * meta.progress;
    ctx.save();
    ctx.beginPath();
    ctx.rect(chartArea.left, 0, revealX - chartArea.left, chart.height);
    ctx.clip();
  },
  afterDraw(chart: Chart) {
    const meta = (chart as any).__reveal;
    if (!meta || meta.progress >= 1) return;
    chart.ctx.restore();
  },
  afterRender(chart: Chart) {
    const active = chart.getActiveElements();
    if (!active.length) return;
    const { ctx, chartArea } = chart;
    const x = active[0]!.element.x;
    ctx.save();
    ctx.beginPath();
    ctx.setLineDash([4, 4]);
    ctx.strokeStyle = "rgba(100, 116, 139, 0.3)";
    ctx.lineWidth = 1;
    ctx.moveTo(x, chartArea.top);
    ctx.lineTo(x, chartArea.bottom);
    ctx.stroke();
    ctx.restore();
  }
};

function startReveal(
  chart: Chart,
  prop: "__reveal" | "__doughnutReveal",
  duration: number,
  ease: (t: number) => number
): void {
  const meta = { progress: 0 };
  (chart as any)[prop] = meta;
  const t0 = performance.now();
  function tick(now: number) {
    if (!(chart as any).ctx || !chart.canvas) return; // กราฟถูก destroy ระหว่าง animation
    const raw = Math.min((now - t0) / duration, 1);
    meta.progress = ease(raw);
    chart.draw();
    if (raw < 1) requestAnimationFrame(tick);
    else {
      meta.progress = 1;
      chart.draw();
    }
  }
  requestAnimationFrame(tick);
}

const doughnutRevealPlugin = {
  id: "doughnutReveal",
  beforeDraw(chart: Chart) {
    const meta = (chart as any).__doughnutReveal;
    if (!meta || meta.progress >= 1) return;
    const { ctx, chartArea } = chart;
    const cx = (chartArea.left + chartArea.right) / 2;
    const cy = (chartArea.top + chartArea.bottom) / 2;
    const r = Math.max(chart.width, chart.height);
    const start = -Math.PI / 2;
    ctx.save();
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.arc(cx, cy, r, start, start + Math.PI * 2 * meta.progress);
    ctx.closePath();
    ctx.clip();
  },
  afterDraw(chart: Chart) {
    const meta = (chart as any).__doughnutReveal;
    if (!meta || meta.progress >= 1) return;
    chart.ctx.restore();
  }
};

/** เส้นเป้าหมาย (อ่านค่าจากตัวชี้วัดที่เลือก) */
const targetLinePlugin = {
  id: "targetLine",
  afterDraw(chart: Chart) {
    const t = selectedIndicator.value?.target;
    const yScale = chart.scales["y"];
    if (!t || !yScale) return;
    const y = yScale.getPixelForValue(t.value);
    if (y < chart.chartArea.top - 1 || y > chart.chartArea.bottom) return;
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.beginPath();
    ctx.setLineDash([6, 4]);
    ctx.strokeStyle = "rgba(27, 37, 89, 0.45)";
    ctx.lineWidth = 1.5;
    ctx.moveTo(chartArea.left, y);
    ctx.lineTo(chartArea.right, y);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.font = `600 11px ${CHART_FONT.family}`;
    ctx.fillStyle = "rgba(27, 37, 89, 0.7)";
    ctx.textAlign = "left";
    ctx.fillText(`เป้า ${t.label}`, chartArea.left + 6, y - 6);
    ctx.restore();
  }
};

/** แถบไฮไลต์เดือนที่เลือก */
const monthBandPlugin = {
  id: "monthBand",
  beforeDatasetsDraw(chart: Chart) {
    if (!selectedMonth.value) return;
    const idx = FISCAL_MONTH_ORDER.indexOf(
      selectedMonth.value as (typeof FISCAL_MONTH_ORDER)[number]
    );
    const xScale = chart.scales["x"];
    if (idx < 0 || !xScale) return;
    const x = xScale.getPixelForValue(idx);
    const w =
      (chart.chartArea.right - chart.chartArea.left) /
      FISCAL_MONTH_ORDER.length;
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.fillStyle = "rgba(67, 97, 238, 0.07)";
    ctx.fillRect(x - w / 2, chartArea.top, w, chartArea.bottom - chartArea.top);
    ctx.restore();
  }
};

function baseTooltipStyle(): Record<string, unknown> {
  return {
    backgroundColor: TOOLTIP_BG,
    titleColor: "#fff",
    bodyColor: "rgba(255,255,255,0.9)",
    titleFont: { ...CHART_FONT, weight: "bold" as const, size: 14 },
    bodyFont: { ...CHART_FONT, size: 13 },
    padding: { top: 12, bottom: 12, left: 16, right: 16 },
    cornerRadius: 14,
    titleMarginBottom: 8
  };
}

/* ════════════════════════════════════════════════
   Chart rendering
   ════════════════════════════════════════════════ */

function renderMonthlyLineChart(animate = true): void {
  destroyChart("monthly");
  const ind = selectedIndicator.value;
  if (!monthlyChartRef.value || !monthly.value || !ind) return;

  const mobile = isMobile();
  const months = monthly.value.months;
  const labels = months.map(m => THAI_MONTHS_SHORT[m.month] ?? String(m.month));
  const values = months.map(m => m.values[ind.code] ?? null);
  const target = ind.target;
  const maxVal = Math.max(...values.map(v => v ?? 0), target?.value ?? 0);

  const chart = new Chart(monthlyChartRef.value, {
    type: "line",
    data: {
      labels,
      datasets: [
        {
          label: `ตัวชี้วัด ${ind.code}`,
          data: values,
          spanGaps: false,
          segment: {
            borderColor: (ctx: any) =>
              targetColor(ctx.p1.parsed.y, target).line,
            backgroundColor: (ctx: any) =>
              targetColor(ctx.p1.parsed.y, target).fill
          },
          borderColor: COLOR.none,
          borderWidth: 3,
          backgroundColor: COLOR.noneFill,
          fill: true,
          tension: 0.4,
          pointBackgroundColor: "#fff",
          pointBorderColor: values.map(v => targetColor(v, target).line),
          pointBorderWidth: 2.5,
          pointRadius: mobile ? 4 : 6,
          pointHoverRadius: mobile ? 8 : 11,
          pointHoverBackgroundColor: values.map(
            v => targetColor(v, target).line
          ),
          pointHoverBorderColor: "#fff",
          pointHoverBorderWidth: 3.5
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: "index", intersect: false },
      animation: false as any,
      plugins: {
        legend: { display: false },
        tooltip: {
          ...baseTooltipStyle(),
          displayColors: false,
          caretSize: 7,
          caretPadding: 8,
          callbacks: {
            title(items) {
              const m = months[items[0]?.dataIndex ?? 0];
              return m ? `${THAI_MONTHS_FULL[m.month]} พ.ศ. ${m.yearBE}` : "";
            },
            label(ctx) {
              const v = ctx.parsed.y;
              if (v == null) return "ไม่มีข้อมูล";
              const lines = [`ค่า: ${fmtPct(v)}%`];
              if (target)
                lines.push(
                  `เป้า: ${target.label}`,
                  meets(v, target) ? "🟢 ผ่านเป้า" : "🔴 ต่ำกว่าเป้า"
                );
              return lines;
            }
          }
        }
      },
      scales: {
        x: {
          grid: { display: false },
          border: { display: false },
          ticks: {
            color: TICK_COLOR,
            font: { ...CHART_FONT, size: mobile ? 9 : 12 },
            maxRotation: 0,
            autoSkip: false
          }
        },
        y: {
          beginAtZero: true,
          suggestedMax: Math.max(100, Math.ceil(maxVal / 10) * 10),
          grid: { color: GRID_COLOR, drawTicks: false },
          border: { display: false },
          ticks: {
            color: TICK_COLOR,
            font: { ...CHART_FONT, size: mobile ? 10 : 12 },
            padding: 8,
            callback: v => `${v}%`
          }
        }
      }
    },
    plugins: [lineRevealPlugin, targetLinePlugin, monthBandPlugin]
  });

  charts.set("monthly", chart);
  if (animate)
    startReveal(
      chart,
      "__reveal",
      mobile ? 1200 : 1600,
      t => 1 - Math.pow(1 - t, 3)
    );
}

function renderMonthlyPie(animate = true): void {
  destroyChart("monthlyPie");
  const row = patientRow.value;
  const canvas = monthlyPieRef.value;
  if (!row || !canvas) {
    monthlyPieLegend.value = [];
    return;
  }

  const withData = row.months.filter(m => (m.value ?? 0) > 0);
  const labels = withData.map(
    m => THAI_MONTHS_SHORT[m.month] ?? String(m.month)
  );
  const values = withData.map(m => m.value ?? 0);
  monthlyPieLegend.value = buildLegendItems(labels, values, PALETTE_TEAL);
  if (!values.length) return;

  const mobile = isMobile();
  const total = values.reduce((a, b) => a + b, 0);
  const colors = values.map((_, i) => PALETTE_TEAL[i % PALETTE_TEAL.length]!);

  const chart = new Chart<"doughnut">(canvas, {
    type: "doughnut",
    data: {
      labels,
      datasets: [
        {
          data: values,
          backgroundColor: colors,
          hoverBackgroundColor: colors.map(c => c + "DD"),
          borderWidth: 2,
          borderColor: "#fff",
          hoverBorderColor: "#fff",
          hoverOffset: 10
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      cutout: "52%",
      animation: false as any,
      layout: { padding: mobile ? 4 : 12 },
      onHover(_e, elements) {
        highlightedPieIndex.value = elements.length ? elements[0]!.index : null;
      },
      plugins: {
        legend: { display: false },
        tooltip: {
          ...baseTooltipStyle(),
          displayColors: true,
          callbacks: {
            title: items => labels[items[0]?.dataIndex ?? 0] ?? "",
            label(ctx) {
              const val = Math.round(ctx.parsed ?? 0);
              const pct = total > 0 ? Math.round((val / total) * 100) : 0;
              return ` ${val.toLocaleString("th-TH")} ราย (${pct}%)`;
            }
          }
        }
      }
    },
    plugins: [doughnutRevealPlugin]
  });

  charts.set("monthlyPie", chart);
  if (animate)
    startReveal(
      chart,
      "__doughnutReveal",
      mobile ? 1000 : 1400,
      t => 1 - Math.pow(1 - t, 4)
    );
}

/* ════════════════════════════════════════════════
   Resize (debounced)
   ════════════════════════════════════════════════ */

let resizeTimer: ReturnType<typeof setTimeout> | null = null;

let lastMobile = isMobile();

function handleResize(): void {
  if (resizeTimer) clearTimeout(resizeTimer);
  resizeTimer = setTimeout(() => {
    const mobile = isMobile();
    if (mobile !== lastMobile) {
      lastMobile = mobile;
      renderMonthlyLineChart(false);
      renderMonthlyPie(false);
    } else {
      resizeAllCharts();
    }
  }, 200);
}

/* ════════════════════════════════════════════════
   Lifecycle
   ════════════════════════════════════════════════ */

onMounted(() => {
  window.addEventListener("resize", handleResize);
  fetchAll();
});

watch(fiscalYear, (val, old) => {
  if (old != null && val !== old) fetchAll();
});

watch(selectedMonth, () => {
  fetchMonthOnly();
});

watch(selectedCode, () => {
  renderMonthlyLineChart();
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
  if (resizeTimer) clearTimeout(resizeTimer);
  destroyAllCharts();
});
</script>

<style scoped>
.dashboard-page {
  --bg: #eeeef4;
  --card: #ffffff;
  --hero-from: #161b40;
  --hero-to: #2b3580;
  --text-1: #1b2559;
  --text-2: #6b7a99;
  --text-3: #a0aec0;
  --border: rgba(27, 37, 89, 0.06);
  --shadow-sm: 0 1px 4px rgba(27, 37, 89, 0.05);
  --shadow-md: 0 6px 24px rgba(27, 37, 89, 0.07);
  --shadow-lg: 0 12px 40px rgba(27, 37, 89, 0.1);
  --pass: #10b981;
  --pass-text: #047857;
  --fail: #ef4444;
  --fail-text: #b91c1c;
  --indigo: #4361ee;
  --r: 18px;
  --r-sm: 14px;

  background: var(--bg);
  font-family: "Sarabun", "Inter", sans-serif;
  padding-bottom: 16px;
}

.fade-enter-active,
.fade-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@keyframes barGrow {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
@keyframes cardPop {
  0% {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
  }
  60% {
    transform: translateY(-3px) scale(1.01);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.anim-slide-up {
  animation: fadeSlideUp 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}
.anim-bar-grow {
  transform-origin: left center;
  animation: barGrow 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}
.anim-fade-in {
  animation: fadeIn 0.4s ease both;
  animation-delay: var(--delay, 0s);
}
.stat-card {
  animation: cardPop 0.6s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}

@media (prefers-reduced-motion: reduce) {
  .anim-slide-up,
  .anim-bar-grow,
  .anim-fade-in,
  .stat-card {
    animation: none !important;
  }
}

/* ── Hero ── */
.hero-header {
  position: relative;
  background: linear-gradient(145deg, var(--hero-from), var(--hero-to));
  padding: 36px 32px 80px;
  border-radius: 0 0 32px 32px;
  overflow: hidden;
  margin-bottom: -44px;
  z-index: 1;
}
.hero-decor {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
  opacity: 0.07;
  background: #fff;
}
.hero-decor--1 {
  width: 280px;
  height: 280px;
  top: -80px;
  right: -60px;
}
.hero-decor--2 {
  width: 140px;
  height: 140px;
  bottom: 30px;
  left: -40px;
  opacity: 0.05;
}
.hero-decor--3 {
  width: 60px;
  height: 60px;
  top: 40px;
  right: 35%;
  opacity: 0.09;
}
.hero-inner {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  max-width: 1280px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}
.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.5);
  letter-spacing: 1.2px;
  text-transform: uppercase;
  margin-bottom: 8px;
}
.hero-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.5);
  animation: pulse-dot 2.5s ease-in-out infinite;
}
@keyframes pulse-dot {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.5;
    transform: scale(0.8);
  }
}
.hero-title {
  font-size: 32px;
  font-weight: 800;
  color: #fff;
  font-family: "Inter", "Sarabun", sans-serif;
  letter-spacing: -0.8px;
  line-height: 1.1;
}
.hero-subtitle {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 6px;
}

/* ── Stat cards ── */
.card-row {
  display: grid;
  grid-template-columns: repeat(var(--cols, 4), 1fr);
  gap: 16px;
  max-width: 1280px;
  margin: 28px auto 0;
  position: relative;
  z-index: 3;
}
.stat-card {
  position: relative;
  display: flex;
  align-items: center;
  gap: 16px;
  background: var(--card);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: var(--r);
  padding: 22px 20px;
  box-shadow: var(--shadow-md);
  overflow: hidden;
  transition:
    transform 0.3s cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 0.3s;
}
.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}
.stat-card__shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 60%;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.06),
    transparent
  );
  transition: left 0.6s;
  pointer-events: none;
}
.stat-card:hover .stat-card__shine {
  left: 120%;
}
.stat-card__icon {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.stat-card__body {
  display: flex;
  flex-direction: column;
  min-width: 0;
}
.stat-card__label {
  font-size: 11px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  margin-bottom: 6px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.stat-card__row {
  display: flex;
  align-items: baseline;
  gap: 6px;
}
.stat-card__value {
  font-size: 30px;
  font-weight: 800;
  line-height: 1;
  font-family: "Inter", "Sarabun", sans-serif;
  letter-spacing: -0.8px;
}
.stat-card__unit {
  font-size: 13px;
  color: var(--text-3);
  font-weight: 500;
}
.stat-card__hint {
  font-size: 11px;
  color: var(--text-3);
  margin-top: 6px;
}
.stat-card--counting {
  border-color: rgba(255, 255, 255, 0.25);
}
.stat-card__value--counting {
  font-variant-numeric: tabular-nums;
}
.stat-card__icon--pulse {
  animation: icon-pulse 0.8s ease-in-out infinite alternate;
}
@keyframes icon-pulse {
  0% {
    transform: scale(1);
    opacity: 0.85;
  }
  100% {
    transform: scale(1.08);
    opacity: 1;
  }
}

/* ── Content ── */
.content-area {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 24px;
  position: relative;
  z-index: 2;
}
.filter-bar {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--r);
  padding: 16px 20px;
  box-shadow: var(--shadow-sm);
  margin: 20px 0;
}
.filter-bar__label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  margin-bottom: 12px;
}
.filter-bar__fields {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.filter-field {
  flex: 0 1 auto;
}
.filter-field :deep(.q-field__control) {
  border-radius: 12px !important;
}
.filter-field :deep(.q-field__native),
.filter-field :deep(.q-field__label) {
  font-size: 13px;
}
.fiscal-field {
  width: 340px;
  max-width: 100%;
}
.month-field {
  width: 260px;
  max-width: 100%;
}

.alert {
  display: flex;
  align-items: center;
  gap: 10px;
  border-radius: var(--r-sm);
  padding: 12px 16px;
  margin-bottom: 20px;
  font-size: 13px;
  border: 1px solid var(--border);
}
.alert__text {
  flex: 1;
}
.alert--error {
  background: rgba(239, 68, 68, 0.08);
  color: var(--fail-text);
}
.alert--info {
  background: var(--card);
  color: var(--text-2);
}

/* ── Panel ── */
.panel {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--r);
  padding: 24px;
  box-shadow: var(--shadow-sm);
  margin-bottom: 20px;
  overflow: hidden;
  transition: box-shadow 0.3s;
}
.panel:hover {
  box-shadow: var(--shadow-md);
}
.panel--flat {
  padding: 4px 8px;
}
.panel__head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
  flex-wrap: wrap;
  gap: 8px;
}
.panel__title {
  display: flex;
  align-items: center;
  font-size: 16px;
  font-weight: 700;
  color: var(--text-1);
}
.panel__sub {
  font-size: 13px;
  color: var(--text-2);
  margin-top: 3px;
  max-width: 640px;
}
.panel__canvas {
  position: relative;
  width: 100%;
  box-sizing: border-box;
}
.panel__canvas canvas {
  display: block;
  width: 100% !important;
  height: 100% !important;
}
.panel__canvas--monthly {
  height: 380px;
}
.panel__canvas--doughnut {
  height: 300px;
}

.tab-row {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  margin-bottom: 16px;
  scrollbar-width: none;
}
.tab-chip {
  flex: none;
  border: 1px solid var(--border);
  background: rgba(27, 37, 89, 0.04);
  color: var(--text-2);
  font:
    600 12px "Sarabun",
    sans-serif;
  padding: 6px 14px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
}
.tab-chip:hover {
  background: rgba(67, 97, 238, 0.08);
  color: var(--indigo);
}
.tab-chip--on {
  background: var(--indigo);
  border-color: var(--indigo);
  color: #fff;
  box-shadow: 0 4px 12px rgba(67, 97, 238, 0.3);
}
.tab-chip--on:hover {
  background: var(--indigo);
  color: #fff;
}

.chart-combo {
  display: flex;
  gap: 24px;
  align-items: flex-start;
}
.chart-combo__bar {
  flex: 3;
  min-width: 0;
}
.chart-combo__pie {
  flex: 2;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* ── HTML bar ── */
.hbar {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.hbar__row {
  display: flex;
  align-items: center;
  gap: 10px;
  position: relative;
  cursor: pointer;
  padding: 6px 8px;
  border-radius: 10px;
  margin: -4px -6px;
  transition:
    opacity 0.3s ease,
    background 0.3s ease,
    transform 0.2s ease;
}
.hbar__row--active {
  background: rgba(67, 97, 238, 0.06);
  transform: scale(1.01);
}
.hbar__row--dimmed {
  opacity: 0.35;
}
.hbar__row:hover {
  background: rgba(0, 0, 0, 0.025);
}
.hbar__rank {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-3);
  min-width: 28px;
  text-align: center;
  flex-shrink: 0;
}
.hbar__info {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.hbar__label-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}
.hbar__label {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-1);
  line-height: 1.35;
  word-break: break-word;
}
.hbar__track {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 28px;
  background: rgba(0, 0, 0, 0.03);
  border-radius: 8px;
  position: relative;
}
.hbar__fill {
  height: 100%;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 0 10px;
  min-width: 4px;
  transition: filter 0.2s;
}
.hbar__fill--pass {
  background: linear-gradient(
    90deg,
    rgba(16, 185, 129, 0.55),
    rgba(5, 150, 105, 0.95)
  );
}
.hbar__fill--fail {
  background: linear-gradient(
    90deg,
    rgba(239, 68, 68, 0.5),
    rgba(220, 38, 38, 0.95)
  );
}
.hbar__fill--indigo {
  background: linear-gradient(
    90deg,
    rgba(67, 97, 238, 0.5),
    rgba(67, 97, 238, 0.95)
  );
}
.hbar__fill--coral {
  background: linear-gradient(
    90deg,
    rgba(232, 109, 58, 0.55),
    rgba(220, 80, 40, 0.95)
  );
}
.hbar__target {
  position: absolute;
  top: -4px;
  bottom: -4px;
  width: 2px;
  border-radius: 1px;
  background: var(--text-1);
  transform: translateX(-1px);
}
.hbar__val-inside {
  font-size: 11px;
  font-weight: 700;
  color: #fff;
  white-space: nowrap;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}
.hbar__val-outside {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-2);
  white-space: nowrap;
  flex-shrink: 0;
}
.hbar__meta {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 4px 10px;
  font-size: 12px;
  color: var(--text-2);
  font-variant-numeric: tabular-nums;
}
.hbar__empty {
  text-align: center;
  padding: 32px;
  color: var(--text-3);
  font-size: 13px;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  flex-shrink: 0;
  font-size: 11px;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 20px;
  white-space: nowrap;
}
.status-pill--pass {
  background: rgba(16, 185, 129, 0.1);
  color: var(--pass-text);
}
.status-pill--fail {
  background: rgba(239, 68, 68, 0.09);
  color: var(--fail-text);
}
.status-pill--no-target,
.status-pill--no-data {
  background: rgba(27, 37, 89, 0.06);
  color: var(--text-2);
}
.txt-pass {
  color: var(--pass-text);
}
.txt-fail {
  color: var(--fail-text);
}

/* ── Pie + legend ── */
.pie-heading {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-2);
  margin-bottom: 12px;
}
.legend-inline {
  display: flex;
  align-items: center;
  gap: 7px;
}
.legend-inline__dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}
.legend-inline__text {
  font-size: 12px;
  color: var(--text-2);
}
.html-legend {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 4px 20px;
  margin-top: 16px;
}
.html-legend__row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 6px;
  min-width: 0;
  border-radius: 8px;
  cursor: pointer;
  transition:
    background 0.2s ease,
    opacity 0.3s ease,
    transform 0.2s ease;
}
.html-legend__row:hover {
  background: rgba(0, 0, 0, 0.03);
}
.html-legend__row--active {
  background: rgba(0, 0, 0, 0.04);
  transform: scale(1.02);
}
.html-legend__row--dimmed {
  opacity: 0.3;
}
.html-legend__dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
  transition: transform 0.2s ease;
}
.html-legend__row:hover .html-legend__dot,
.html-legend__row--active .html-legend__dot {
  transform: scale(1.3);
}
.html-legend__name {
  font-size: 13px;
  color: var(--text-1);
  font-weight: 500;
  flex: 1;
  min-width: 0;
}
.html-legend__pct {
  font-size: 12px;
  color: var(--text-2);
  font-weight: 600;
  flex-shrink: 0;
}

.tag {
  display: inline-flex;
  align-items: center;
  font-size: 11px;
  font-weight: 700;
  padding: 5px 14px;
  border-radius: 20px;
}
.tag--teal {
  background: rgba(14, 165, 160, 0.09);
  color: #0d9488;
}
.tag--coral {
  background: rgba(242, 132, 92, 0.09);
  color: #e86d3a;
}

/* ── Segmented ── */
.seg {
  display: inline-flex;
  background: rgba(27, 37, 89, 0.05);
  border-radius: 12px;
  padding: 3px;
}
.seg__btn {
  border: 0;
  background: transparent;
  color: var(--text-2);
  font:
    600 12px "Sarabun",
    sans-serif;
  padding: 6px 14px;
  border-radius: 9px;
  cursor: pointer;
  transition: all 0.2s;
}
.seg__btn--on {
  background: var(--card);
  color: var(--text-1);
  box-shadow: var(--shadow-sm);
}
.seg__btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}
.seg-group {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

/* ── Infographic ── */
.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(290px, 100%), 1fr));
  gap: 16px;
}
.info-card {
  --accent: var(--indigo);
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 18px 18px 14px;
  border-radius: var(--r-sm);
  background: linear-gradient(
    180deg,
    color-mix(in srgb, var(--accent) 6%, #fff),
    #fff 55%
  );
  border: 1px solid var(--border);
  overflow: hidden;
  transition:
    transform 0.25s cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 0.25s,
    border-color 0.25s;
}
.info-card::before {
  content: "";
  position: absolute;
  inset: 0 0 auto 0;
  height: 4px;
  background: var(--accent);
}
.info-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}
.info-card--active {
  border-color: color-mix(in srgb, var(--accent) 45%, transparent);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 14%, transparent);
}
.info-card--click {
  cursor: pointer;
}
.info-card__top {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  min-height: 40px;
}
.info-card__code {
  flex-shrink: 0;
  font-size: 11px;
  font-weight: 800;
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 12%, transparent);
  padding: 3px 8px;
  border-radius: 8px;
}
.info-card__name {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-1);
  line-height: 1.4;
}
.info-card__figure {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 4px 6px;
}
.info-card__big {
  font:
    800 36px/1 "Inter",
    "Sarabun",
    sans-serif;
  letter-spacing: -1px;
  color: var(--accent);
  font-variant-numeric: tabular-nums;
}
.info-card__unit {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-3);
}
.info-card__share {
  margin-left: auto;
  font-size: 11px;
  font-weight: 700;
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 10%, transparent);
  padding: 3px 9px;
  border-radius: 20px;
}
.info-card__foot {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: var(--text-2);
  border-top: 1px dashed var(--border);
  padding-top: 10px;
}

/* mini bar chart 12 เดือน */
.mini-bars__plot {
  position: relative;
  display: flex;
  align-items: flex-end;
  gap: 4px;
  height: 64px;
  padding-bottom: 1px;
  border-bottom: 1px solid rgba(27, 37, 89, 0.08);
}
.mini-bars__col {
  flex: 1;
  height: 100%;
  display: flex;
  align-items: flex-end;
  border-radius: 4px;
  cursor: default;
}
.mini-bars__col--on {
  background: rgba(67, 97, 238, 0.08);
}
.mini-bars__bar {
  width: 100%;
  min-height: 2px;
  border-radius: 4px 4px 2px 2px;
  background: color-mix(in srgb, var(--accent) 45%, transparent);
  transform-origin: bottom;
  animation: barRise 0.6s cubic-bezier(0.22, 1, 0.36, 1) both;
  transition: filter 0.2s;
}
.mini-bars__col:hover .mini-bars__bar {
  filter: brightness(0.9);
}
.mini-bars__col--peak .mini-bars__bar {
  background: var(--accent);
}
.mini-bars__col--pass .mini-bars__bar {
  background: var(--pass);
}
.mini-bars__col--fail .mini-bars__bar {
  background: var(--fail);
}
.mini-bars__col--neutral .mini-bars__bar {
  background: var(--indigo);
}
.mini-bars__col--none .mini-bars__bar {
  background: rgba(27, 37, 89, 0.1);
}
.mini-bars__target {
  position: absolute;
  left: 0;
  right: 0;
  border-top: 1.5px dashed rgba(27, 37, 89, 0.45);
  pointer-events: none;
  z-index: 1;
}
.mini-bars__labels {
  display: flex;
  gap: 4px;
  margin-top: 4px;
}
.mini-bars__labels span {
  flex: 1;
  text-align: center;
  font-size: 9px;
  color: var(--text-3);
  white-space: nowrap;
  overflow: hidden;
}
.mini-bars__labels .mini-bars__lbl--on {
  color: var(--indigo);
  font-weight: 700;
}
@keyframes barRise {
  from {
    transform: scaleY(0);
  }
  to {
    transform: scaleY(1);
  }
}

/* วงแหวนค่าทั้งปี */
.info-ring-row {
  display: flex;
  align-items: center;
  gap: 16px;
}
.info-ring {
  --p: 0;
  flex-shrink: 0;
  width: 96px;
  height: 96px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: conic-gradient(
    var(--accent) calc(var(--p) * 1%),
    rgba(27, 37, 89, 0.07) 0
  );
}
.info-ring__inner {
  width: 74px;
  height: 74px;
  border-radius: 50%;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
}
.info-ring__val {
  font:
    800 20px/1 "Inter",
    "Sarabun",
    sans-serif;
  color: var(--accent);
  letter-spacing: -0.5px;
}
.info-ring__pct {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-3);
  margin-left: 1px;
}
.info-ring-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
  min-width: 0;
}
.info-ring-meta__line {
  font-size: 12px;
  color: var(--text-2);
}

@media (prefers-reduced-motion: reduce) {
  .mini-bars__bar {
    animation: none !important;
  }
}

/* ── สรุปตัวชี้วัด (ใต้กราฟเส้น) ── */
.ind-sum {
  --accent: var(--indigo);
  margin-top: 20px;
  padding-top: 18px;
  border-top: 1px dashed rgba(27, 37, 89, 0.1);
}
.ind-sum__head {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 700;
  color: var(--text-1);
  margin-bottom: 12px;
}
.ind-sum__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.ind-sum__tile {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(27, 37, 89, 0.03);
  border: 1px solid var(--border);
  min-width: 0;
}
.ind-sum__tile--main {
  background: color-mix(in srgb, var(--accent) 8%, #fff);
  border-color: color-mix(in srgb, var(--accent) 25%, transparent);
}
.ind-sum__label {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  font-size: 11px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.4px;
}
.ind-sum__big {
  font:
    800 34px/1.05 "Inter",
    "Sarabun",
    sans-serif;
  letter-spacing: -1px;
  color: var(--accent);
}
.ind-sum__big small,
.ind-sum__val small {
  font-size: 0.5em;
  font-weight: 600;
  color: var(--text-3);
  letter-spacing: 0;
}
.ind-sum__val {
  font:
    800 20px/1.15 "Inter",
    "Sarabun",
    sans-serif;
  color: var(--text-1);
  letter-spacing: -0.4px;
}
.ind-sum__sub {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  font-size: 12px;
  color: var(--text-2);
  font-variant-numeric: tabular-nums;
}
.ind-sum__dots {
  display: flex;
  gap: 3px;
  margin-top: 2px;
}
.ind-sum__dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  cursor: default;
}
.ind-sum__dot--pass {
  background: var(--pass);
}
.ind-sum__dot--fail {
  background: var(--fail);
}
.ind-sum__dot--neutral {
  background: var(--indigo);
}
.ind-sum__dot--none {
  background: rgba(27, 37, 89, 0.12);
}
.ind-sum__insight {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(245, 158, 11, 0.08);
  color: #92400e;
  font-size: 13px;
  line-height: 1.6;
}
.ind-sum__insight .q-icon {
  color: #f59e0b;
  flex-shrink: 0;
  margin-top: 2px;
}

@media (max-width: 599px) {
  .ind-sum__grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }
  .ind-sum__tile--main {
    grid-column: span 2;
  }
  .ind-sum__big {
    font-size: 28px;
  }
  .ind-sum__val {
    font-size: 17px;
  }
}

/* ── Table ── */
.table-wrap {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin: 0 -24px -24px;
}
.data-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}
.data-table th,
.data-table td {
  padding: 11px 10px;
  text-align: right;
  border-top: 1px solid var(--border);
  white-space: nowrap;
  color: var(--text-1);
}
.data-table th {
  font-size: 12px;
  font-weight: 700;
  color: var(--text-2);
  background: #f8f8fc;
}
.data-table tbody tr:hover td {
  background: rgba(67, 97, 238, 0.04);
}
.data-table__sticky {
  position: sticky;
  left: 0;
  z-index: 1;
  text-align: left !important;
  background: var(--card);
  white-space: normal !important;
  min-width: 240px;
  max-width: 380px;
  padding-left: 24px !important;
  box-shadow: 1px 0 0 var(--border);
}
th.data-table__sticky {
  background: #f8f8fc;
}
.data-table__code {
  display: inline-block;
  min-width: 30px;
  margin-right: 6px;
  font-weight: 700;
  color: var(--text-3);
}
.data-table__on {
  background: rgba(67, 97, 238, 0.07);
  color: var(--indigo) !important;
  font-weight: 700;
}
.data-table__null {
  color: var(--text-3) !important;
}
.data-table__total {
  font-weight: 800;
  padding-right: 24px !important;
}
.data-table td.txt-pass {
  color: var(--pass-text);
}
.data-table td.txt-fail {
  color: var(--fail-text);
}

.warn-list {
  margin: 0 0 12px;
  padding-left: 34px;
  color: var(--text-2);
  font-size: 13px;
  line-height: 1.8;
}

.twin-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}
.twin-grid .panel {
  margin-bottom: 0;
}
.dash-footer {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 4px;
  text-align: center;
  padding: 20px 16px 8px;
  font-size: 12px;
  color: var(--text-3);
}

/* ── Responsive ── */
.pie-body {
  display: flex;
  flex-direction: column;
}
.tab-row::-webkit-scrollbar {
  display: none;
}
.tab-row {
  scroll-snap-type: x proximity;
  -webkit-overflow-scrolling: touch;
}
.tab-chip {
  scroll-snap-align: start;
}
.hbar__label-row {
  flex-wrap: wrap;
}

/* จอใหญ่ (≥1600px): ขยายพื้นที่ให้กว้างขึ้น */
@media (min-width: 1600px) {
  .hero-inner,
  .card-row,
  .content-area {
    max-width: 1480px;
  }
  .panel__canvas--monthly {
    height: 420px;
  }
}

/* Tablet (600–1024px): โดนัทกับ legend วางคู่กัน ไม่ต้องเลื่อนยาว */
@media (min-width: 600px) and (max-width: 1024px) {
  .chart-combo__pie {
    width: 100%;
  }
  .pie-body {
    display: grid;
    grid-template-columns: minmax(220px, 280px) 1fr;
    align-items: center;
    gap: 24px;
  }
  .pie-body .html-legend {
    margin-top: 0;
  }
  .ind-sum__grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
@media (max-width: 1024px) {
  .twin-grid {
    grid-template-columns: 1fr;
  }
  /* แนวตั้งต้อง stretch ไม่งั้นกราฟหดตามเนื้อหา */
  .chart-combo {
    flex-direction: column;
    align-items: stretch;
  }
  .card-row {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (max-width: 768px) {
  .hero-header {
    padding: 28px 20px 72px;
    border-radius: 0 0 26px 26px;
  }
  .hero-title {
    font-size: 26px;
  }
  .content-area {
    padding: 0 16px;
  }
  .card-row {
    gap: 12px;
  }
  .stat-card {
    padding: 18px 16px;
    gap: 12px;
  }
  .stat-card__icon {
    width: 46px;
    height: 46px;
    border-radius: 12px;
  }
  .stat-card__value {
    font-size: 26px;
  }
  .panel {
    padding: 20px;
    border-radius: var(--r-sm);
  }
  .panel__canvas--monthly {
    height: 320px;
  }
  .panel__canvas--doughnut {
    height: 260px;
  }
  .fiscal-field {
    width: 280px;
  }
  .filter-bar {
    border-radius: var(--r-sm);
    padding: 14px 16px;
  }
  .chart-combo {
    flex-direction: column;
    gap: 16px;
  }
  .table-wrap {
    margin: 0 -20px -20px;
  }
}
@media (max-width: 599px) {
  .hero-header {
    padding: 24px 16px 68px;
    border-radius: 0 0 24px 24px;
    margin-bottom: -40px;
  }
  .hero-decor--1 {
    width: 180px;
    height: 180px;
    top: -50px;
    right: -40px;
  }
  .hero-decor--3 {
    display: none;
  }
  .hero-eyebrow {
    font-size: 10px;
  }
  .hero-title {
    font-size: 24px;
  }
  .hero-subtitle {
    font-size: 12px;
  }
  .card-row {
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-top: 20px;
  }
  .stat-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
    padding: 14px;
    border-radius: var(--r-sm);
  }
  .stat-card:hover {
    transform: none;
    box-shadow: var(--shadow-md);
  }
  .stat-card__icon {
    width: 40px;
    height: 40px;
    border-radius: 11px;
  }
  .stat-card__icon :deep(.q-icon) {
    font-size: 20px !important;
  }
  .stat-card__label {
    font-size: 10px;
    white-space: normal;
  }
  .stat-card__value {
    font-size: 22px;
  }
  .stat-card__unit {
    font-size: 11px;
  }
  .content-area {
    padding: 0 12px;
  }
  .filter-bar {
    padding: 12px;
    margin: 16px 0;
    border-radius: var(--r-sm);
  }
  .filter-bar__fields {
    flex-direction: column;
    align-items: stretch;
    gap: 8px;
  }
  .fiscal-field,
  .month-field {
    width: 100% !important;
  }
  .panel {
    padding: 14px;
    margin-bottom: 14px;
    border-radius: var(--r-sm);
  }
  .panel__head {
    margin-bottom: 12px;
  }
  .panel__title {
    font-size: 14px;
  }
  .panel__sub {
    font-size: 12px;
  }
  .panel__canvas--monthly {
    height: 260px;
  }
  .panel__canvas--doughnut {
    height: 220px;
  }
  .twin-grid {
    gap: 14px;
  }
  .tag {
    font-size: 10px;
    padding: 3px 10px;
  }
  .pie-heading {
    font-size: 12px;
    margin-bottom: 8px;
  }
  .html-legend {
    grid-template-columns: 1fr 1fr;
    gap: 2px 10px;
    margin-top: 12px;
  }
  .html-legend__name {
    font-size: 12px;
  }
  .html-legend__pct {
    font-size: 11px;
  }
  .hbar {
    gap: 10px;
  }
  .hbar__label {
    font-size: 12px;
  }
  .hbar__track {
    height: 24px;
    border-radius: 6px;
  }
  .hbar__fill {
    border-radius: 6px;
    padding: 0 6px;
  }
  .hbar__val-inside,
  .hbar__val-outside {
    font-size: 10px;
  }
  .hbar__rank {
    font-size: 10px;
    min-width: 22px;
  }
  .table-wrap {
    margin: 0 -14px -14px;
  }
  .data-table__sticky {
    min-width: 170px;
    max-width: 200px;
    font-size: 12px;
    padding-left: 14px !important;
  }
}
@media (max-width: 599px) {
  /* หัว panel: ปุ่มสลับมุมมองเต็มความกว้าง กดง่าย */
  .panel__head {
    flex-direction: column;
    align-items: stretch;
  }
  .legend-inline {
    align-self: flex-start;
  }
  .seg-group {
    width: 100%;
  }
  .seg-group .seg {
    flex: 1;
  }
  .seg__btn {
    flex: 1;
    justify-content: center;
    padding: 8px 10px;
  }
  .tag {
    align-self: flex-start;
  }
  .chart-combo {
    gap: 20px;
  }
  .ind-sum {
    margin-top: 14px;
    padding-top: 14px;
  }
  .ind-sum__insight {
    font-size: 12px;
    padding: 10px 12px;
  }
  .info-grid {
    gap: 12px;
  }
  .info-card {
    padding: 16px 14px 12px;
    gap: 12px;
  }
  .info-card__big {
    font-size: 30px;
  }
  .info-ring {
    width: 84px;
    height: 84px;
  }
  .info-ring__inner {
    width: 64px;
    height: 64px;
  }
  .info-ring__val {
    font-size: 17px;
  }
  .mini-bars__labels span {
    font-size: 8px;
  }
  .dash-footer {
    font-size: 11px;
    padding: 16px 12px 4px;
  }
}
@media (max-width: 380px) {
  .hero-header {
    padding: 20px 12px 60px;
    margin-bottom: -36px;
  }
  .hero-title {
    font-size: 22px;
  }
  .content-area {
    padding: 0 10px;
  }
  .card-row {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  .stat-card {
    flex-direction: row;
    align-items: center;
    gap: 12px;
    padding: 14px;
  }
  .panel__canvas--monthly {
    height: 220px;
  }
  .panel {
    padding: 12px;
  }
}
@media (hover: none) and (pointer: coarse) {
  /* จอสัมผัส: ปิด hover ที่ทำให้การ์ดค้างลอย และขยายพื้นที่กด */
  .info-card:hover,
  .panel:hover {
    transform: none;
    box-shadow: var(--shadow-sm);
  }
  .hbar__row:hover {
    background: transparent;
  }
  .tab-chip {
    min-height: 36px;
  }
  .seg__btn {
    min-height: 36px;
  }
  .html-legend__row {
    min-height: 32px;
  }
  .stat-card:hover {
    transform: none;
    box-shadow: var(--shadow-md);
  }
  .stat-card__shine {
    display: none;
  }
  .filter-field :deep(.q-field__control) {
    min-height: 44px;
  }
}
</style>

<!-- Global tooltip style (unscoped) -->
<style>
.hbar-tooltip {
  background: rgba(27, 37, 89, 0.95) !important;
  border-radius: 14px !important;
  padding: 12px 16px !important;
  font-family: "Sarabun", "Inter", sans-serif;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
  max-width: 320px;
}
.hbar-tooltip__name {
  font-size: 13px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 6px;
  line-height: 1.35;
}
.hbar-tooltip__val {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 2px;
}
.hbar-tooltip__pct {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
}
</style>