using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace FL.Class
{
    public class EightTextClass
    {
        //----------Eight Text----------

        #region 基本
        
        /// <summary>
        /// 性別
        /// </summary>
        public string ddlSex { get; set; } 
        /// <summary>
        /// 出生年/年
        /// </summary>
        public string ddlYear { get; set; }
        /// <summary>
        /// 出生月/月
        /// </summary>
        public string ddlMonth { get; set; }
        /// <summary>
        /// 出生日/日
        /// </summary>
        public string ddlDay { get; set; }
        /// <summary>
        /// 出生時/時
        /// </summary>
        public string ddlHour { get; set; }
        /// <summary>
        /// 出生分/分
        /// </summary>
        public string ddlMinute { get; set; }
        /// <summary>
        /// 流年年份
        /// </summary>
        public string ddlFleeting { get; set; }
        /// <summary>
        /// 年月日時盤
        /// </summary>
        public string ddlPlate { get; set; }
        /// <summary>
        /// 是否為流年/所求下拉選單連動
        /// </summary>
        public string mode { get; set; }
        /// <summary>
        /// 出生日期時間
        /// </summary>
        public string CustData { get; set; }
        /// <summary>
        /// 星座
        /// </summary>
        public string LabelConstellationName { get; set; }
        /// <summary>
        /// 生肖
        /// </summary>
        public string LabelChineseZodiac { get; set; }
        /// <summary>
        /// 陰/陽 / 乾/坤造
        /// </summary>
        public string LabelSex { get; set; }
        /// <summary>
        /// 節氣區間
        /// </summary>
        public string LabelDayBetween { get; set; }
        /// <summary>
        /// 胎元天干
        /// </summary>
        public string LabelFetusT { get; set; }
        /// <summary>
        /// 胎元地支
        /// </summary>
        public string LabelFetusD { get; set; }

        #endregion

        #region 四柱八字

        /// <summary>
        /// 年干
        /// </summary>
        public string LabelE1 { get; set; }
        /// <summary>
        /// 年支
        /// </summary>
        public string LabelE2 { get; set; }
        /// <summary>
        /// 月干
        /// </summary>
        public string LabelE3 { get; set; }
        /// <summary>
        /// 月支
        /// </summary>
        public string LabelE4 { get; set; }
        /// <summary>
        /// 日干
        /// </summary>
        public string LabelE5 { get; set; }
        /// <summary>
        /// 日支
        /// </summary>
        public string LabelE6 { get; set; }
        /// <summary>
        /// 時干
        /// </summary>
        public string LabelE7 { get; set; }
        /// <summary>
        /// 時支
        /// </summary>
        public string LabelE8 { get; set; }

        #endregion

        #region 大運
        
        /// <summary>
        /// 大運-第一運歲數
        /// </summary>
        public string LabelN1 { get; set; }
        /// <summary>
        /// 大運-第二運歲數
        /// </summary>
        public string LabelN2 { get; set; }
        /// <summary>
        /// 大運-第三運歲數
        /// </summary>
        public string LabelN3 { get; set; }
        /// <summary>
        /// 大運-第四運歲數
        /// </summary>
        public string LabelN4 { get; set; }
        /// <summary>
        /// 大運-第五運歲數
        /// </summary>
        public string LabelN5 { get; set; }
        /// <summary>
        /// 大運-第六運歲數
        /// </summary>
        public string LabelN6 { get; set; }
        /// <summary>
        /// 大運-第七運歲數
        /// </summary>
        public string LabelN7 { get; set; }
        /// <summary>
        /// 大運-第八運歲數
        /// </summary>
        public string LabelN8 { get; set; }
        /// <summary>
        /// 大運-第一運天干
        /// </summary>
        public string LabelB1 { get; set; }
        /// <summary>
        /// 大運-第一運地支
        /// </summary>
        public string LabelB2 { get; set; }
        /// <summary>
        /// 大運-第二運天干
        /// </summary>
        public string LabelB3 { get; set; }
        /// <summary>
        /// 大運-第二運地支
        /// </summary>
        public string LabelB4 { get; set; }
        /// <summary>
        /// 大運-第三運天干
        /// </summary>
        public string LabelB5 { get; set; }
        /// <summary>
        /// 大運-第三運地支
        /// </summary>
        public string LabelB6 { get; set; }
        /// <summary>
        /// 大運-第四運天干
        /// </summary>
        public string LabelB7 { get; set; }
        /// <summary>
        /// 大運-第四運地支
        /// </summary>
        public string LabelB8 { get; set; }
        /// <summary>
        /// 大運-第五運天干
        /// </summary>
        public string LabelB9 { get; set; }
        /// <summary>
        /// 大運-第五運地支
        /// </summary>
        public string LabelB10 { get; set; }
        /// <summary>
        /// 大運-第六運天干
        /// </summary>
        public string LabelB11 { get; set; }
        /// <summary>
        /// 大運-第六運地支
        /// </summary>
        public string LabelB12 { get; set; }
        /// <summary>
        /// 大運-第七運天干
        /// </summary>
        public string LabelB13 { get; set; }
        /// <summary>
        /// 大運-第七運地支
        /// </summary>
        public string LabelB14 { get; set; }
        /// <summary>
        /// 大運-第八運天干
        /// </summary>
        public string LabelB15 { get; set; }
        /// <summary>
        /// 大運-第八運地支
        /// </summary>
        public string LabelB16 { get; set; }

        #endregion

        #region 24節氣
        
        /// <summary>
        /// 哪一年的24節氣
        /// </summary>
        public string Label24 { get; set; }
        /// <summary>
        /// 節令-小寒
        /// </summary>
        public string Label24_1 { get; set; }
        /// <summary>
        /// 中氣-大寒
        /// </summary>
        public string Label24_2 { get; set; }
        /// <summary>
        /// 節令-立春
        /// </summary>
        public string Label24_3 { get; set; }
        /// <summary>
        /// 中氣-雨水
        /// </summary>
        public string Label24_4 { get; set; }
        /// <summary>
        /// 節令-驚螫
        /// </summary>
        public string Label24_5 { get; set; }
        /// <summary>
        /// 中氣-春分
        /// </summary>
        public string Label24_6 { get; set; }
        /// <summary>
        /// 節令-清明
        /// </summary>
        public string Label24_7 { get; set; }
        /// <summary>
        /// 中氣-穀雨
        /// </summary>
        public string Label24_8 { get; set; }
        /// <summary>
        /// 節令-立夏
        /// </summary>
        public string Label24_9 { get; set; }
        /// <summary>
        /// 中氣-小滿
        /// </summary>
        public string Label24_10 { get; set; }
        /// <summary>
        /// 節令-芒種
        /// </summary>
        public string Label24_11 { get; set; }
        /// <summary>
        /// 中氣-夏至
        /// </summary>
        public string Label24_12 { get; set; }
        /// <summary>
        /// 節令-小暑
        /// </summary>
        public string Label24_13 { get; set; }
        /// <summary>
        /// 中氣-大暑
        /// </summary>
        public string Label24_14 { get; set; }
        /// <summary>
        /// 節令-立秋
        /// </summary>
        public string Label24_15 { get; set; }
        /// <summary>
        /// 中氣-處暑
        /// </summary>
        public string Label24_16 { get; set; }
        /// <summary>
        /// 節令-白露
        /// </summary>
        public string Label24_17 { get; set; }
        /// <summary>
        /// 中氣-秋分
        /// </summary>
        public string Label24_18 { get; set; }
        /// <summary>
        /// 節令-寒露
        /// </summary>
        public string Label24_19 { get; set; }
        /// <summary>
        /// 中氣-霜降
        /// </summary>
        public string Label24_20 { get; set; }
        /// <summary>
        /// 節令-立冬
        /// </summary>
        public string Label24_21 { get; set; }
        /// <summary>
        /// 中氣-小雪
        /// </summary>
        public string Label24_22 { get; set; }
        /// <summary>
        /// 節令-大雪
        /// </summary>
        public string Label24_23 { get; set; }
        /// <summary>
        /// 中氣-冬至
        /// </summary>
        public string Label24_24 { get; set; }

        #endregion

        #region 八字十神
        
        /// <summary>
        /// 年干八字十神第一個字
        /// </summary>
        public string Label10_Year { get; set; }
        /// <summary>
        /// 年干八字十神第二個字
        /// </summary>
        public string Label10_Year2 { get; set; }
        /// <summary>
        /// 月干八字十神第一個字
        /// </summary>
        public string Label10_Month { get; set; }
        /// <summary>
        /// 月干八字十神第二個字
        /// </summary>
        public string Label10_Month2 { get; set; }
        /// <summary>
        /// 時干八字十神第一個字
        /// </summary>
        public string Label10_Hour { get; set; }
        /// <summary>
        /// 時干八字十神第二個字
        /// </summary>
        public string Label10_Hour2 { get; set; }
        /// <summary>
        /// 年支地支藏干
        /// </summary>
        public string LabelDHideT1 { get; set; }
        /// <summary>
        /// 月支地支藏干
        /// </summary>
        public string LabelDHideT2 { get; set; }
        /// <summary>
        /// 日支地支藏干
        /// </summary>
        public string LabelDHideT3 { get; set; }
        /// <summary>
        /// 時支地支藏干
        /// </summary>
        public string LabelDHideT4 { get; set; }
        /// <summary>
        /// 年支地支藏干十神
        /// </summary>
        public string LabelDHideTTen1 { get; set; }
        /// <summary>
        /// 月支地支藏干十神
        /// </summary>
        public string LabelDHideTTen2 { get; set; }
        /// <summary>
        /// 日支地支藏干十神
        /// </summary>
        public string LabelDHideTTen3 { get; set; }
        /// <summary>
        /// 時支地支藏干十神
        /// </summary>
        public string LabelDHideTTen4 { get; set; }

        #endregion

        #region 命宮
        
        /// <summary>
        /// 命宮天干
        /// </summary>
        public string LabelLifePalaceT { get; set; }
        /// <summary>
        /// 命宮地支
        /// </summary>
        public string LabelLifePalaceD { get; set; }

        #endregion

        #region 流年月
        
        /// <summary>
        /// 流年吉神
        /// </summary>
        public string LabelFleetingGood { get; set; }
        /// <summary>
        /// 流年兇神
        /// </summary>
        public string LabelFleetingBad { get; set; }
        /// <summary>
        /// 流月寅月吉神
        /// </summary>
        public string LabelFlowMonthGood1 { get; set; }
        /// <summary>
        /// 流月卯月吉神
        /// </summary>
        public string LabelFlowMonthGood2 { get; set; }
        /// <summary>
        /// 流月辰月吉神
        /// </summary>
        public string LabelFlowMonthGood3 { get; set; }
        /// <summary>
        /// 流月巳月吉神
        /// </summary>
        public string LabelFlowMonthGood4 { get; set; }
        /// <summary>
        /// 流月午月吉神
        /// </summary>
        public string LabelFlowMonthGood5 { get; set; }
        /// <summary>
        /// 流月未月吉神
        /// </summary>
        public string LabelFlowMonthGood6 { get; set; }
        /// <summary>
        /// 流月申月吉神
        /// </summary>
        public string LabelFlowMonthGood7 { get; set; }
        /// <summary>
        /// 流月酉月吉神
        /// </summary>
        public string LabelFlowMonthGood8 { get; set; }
        /// <summary>
        /// 流月戌月吉神
        /// </summary>
        public string LabelFlowMonthGood9 { get; set; }
        /// <summary>
        /// 流月亥月吉神
        /// </summary>
        public string LabelFlowMonthGood10 { get; set; }
        /// <summary>
        /// 流月子月吉神
        /// </summary>
        public string LabelFlowMonthGood11 { get; set; }
        /// <summary>
        /// 流月丑月吉神
        /// </summary>
        public string LabelFlowMonthGood12 { get; set; }
        /// <summary>
        /// 流月寅月兇神
        /// </summary>
        public string LabelFlowMonthBad1 { get; set; }
        /// <summary>
        /// 流月卯月兇神
        /// </summary>
        public string LabelFlowMonthBad2 { get; set; }
        /// <summary>
        /// 流月辰月兇神
        /// </summary>
        public string LabelFlowMonthBad3 { get; set; }
        /// <summary>
        /// 流月巳月兇神
        /// </summary>
        public string LabelFlowMonthBad4 { get; set; }
        /// <summary>
        /// 流月午月兇神
        /// </summary>
        public string LabelFlowMonthBad5 { get; set; }
        /// <summary>
        /// 流月未月兇神
        /// </summary>
        public string LabelFlowMonthBad6 { get; set; }
        /// <summary>
        /// 流月申月兇神
        /// </summary>
        public string LabelFlowMonthBad7 { get; set; }
        /// <summary>
        /// 流月酉月兇神
        /// </summary>
        public string LabelFlowMonthBad8 { get; set; }
        /// <summary>
        /// 流月戌月兇神
        /// </summary>
        public string LabelFlowMonthBad9 { get; set; }
        /// <summary>
        /// 流月亥月兇神
        /// </summary>
        public string LabelFlowMonthBad10 { get; set; }
        /// <summary>
        /// 流月子月兇神
        /// </summary>
        public string LabelFlowMonthBad11 { get; set; }
        /// <summary>
        /// 流月丑月兇神
        /// </summary>
        public string LabelFlowMonthBad12 { get; set; }
        /// <summary>
        /// 流月祿元
        /// </summary>
        public string LabelLuYuan { get; set; }
        /// <summary>
        /// 流月文昌
        /// </summary>
        public string LabelWenchang { get; set; }
        /// <summary>
        /// 流月寅月天干
        /// </summary>
        public string LabelFlowMonthT1 { get; set; }
        /// <summary>
        /// 流月卯月天干
        /// </summary>
        public string LabelFlowMonthT2 { get; set; }
        /// <summary>
        /// 流月辰月天干
        /// </summary>
        public string LabelFlowMonthT3 { get; set; }
        /// <summary>
        /// 流月巳月天干
        /// </summary>
        public string LabelFlowMonthT4 { get; set; }
        /// <summary>
        /// 流月午月天干
        /// </summary>
        public string LabelFlowMonthT5 { get; set; }
        /// <summary>
        /// 流月未月天干
        /// </summary>
        public string LabelFlowMonthT6 { get; set; }
        /// <summary>
        /// 流月申月天干
        /// </summary>
        public string LabelFlowMonthT7 { get; set; }
        /// <summary>
        /// 流月酉月天干
        /// </summary>
        public string LabelFlowMonthT8 { get; set; }
        /// <summary>
        /// 流月戌月天干
        /// </summary>
        public string LabelFlowMonthT9 { get; set; }
        /// <summary>
        /// 流月亥月天干
        /// </summary>
        public string LabelFlowMonthT10 { get; set; }
        /// <summary>
        /// 流月子月天干
        /// </summary>
        public string LabelFlowMonthT11 { get; set; }
        /// <summary>
        /// 流月丑月天干
        /// </summary>
        public string LabelFlowMonthT12 { get; set; }
        /// <summary>
        /// 流月寅月地支
        /// </summary>
        public string LabelFlowMonthD1 { get; set; }
        /// <summary>
        /// 流月卯月地支
        /// </summary>
        public string LabelFlowMonthD2 { get; set; }
        /// <summary>
        /// 流月辰月地支
        /// </summary>
        public string LabelFlowMonthD3 { get; set; }
        /// <summary>
        /// 流月巳月地支
        /// </summary>
        public string LabelFlowMonthD4 { get; set; }
        /// <summary>
        /// 流月午月地支
        /// </summary>
        public string LabelFlowMonthD5 { get; set; }
        /// <summary>
        /// 流月未月地支
        /// </summary>
        public string LabelFlowMonthD6 { get; set; }
        /// <summary>
        /// 流月申月地支
        /// </summary>
        public string LabelFlowMonthD7 { get; set; }
        /// <summary>
        /// 流月酉月地支
        /// </summary>
        public string LabelFlowMonthD8 { get; set; }
        /// <summary>
        /// 流月戌月地支
        /// </summary>
        public string LabelFlowMonthD9 { get; set; }
        /// <summary>
        /// 流月亥月地支
        /// </summary>
        public string LabelFlowMonthD10 { get; set; }
        /// <summary>
        /// 流月子月地支
        /// </summary>
        public string LabelFlowMonthD11 { get; set; }
        /// <summary>
        /// 流月丑月地支
        /// </summary>
        public string LabelFlowMonthD12 { get; set; }
        /// <summary>
        /// 流月寅月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT1 { get; set; }
        /// <summary>
        /// 流月卯月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT2 { get; set; }
        /// <summary>
        /// 流月辰月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT3 { get; set; }
        /// <summary>
        /// 流月巳月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT4 { get; set; }
        /// <summary>
        /// 流月午月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT5 { get; set; }
        /// <summary>
        /// 流月未月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT6 { get; set; }
        /// <summary>
        /// 流月申月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT7 { get; set; }
        /// <summary>
        /// 流月酉月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT8 { get; set; }
        /// <summary>
        /// 流月戌月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT9 { get; set; }
        /// <summary>
        /// 流月亥月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT10 { get; set; }
        /// <summary>
        /// 流月子月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT11 { get; set; }
        /// <summary>
        /// 流月丑月十神第一個字
        /// </summary>
        public string LabelFlowMonthTenT12 { get; set; }
        /// <summary>
        /// 流月寅月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD1 { get; set; }
        /// <summary>
        /// 流月卯月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD2 { get; set; }
        /// <summary>
        /// 流月辰月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD3 { get; set; }
        /// <summary>
        /// 流月巳月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD4 { get; set; }
        /// <summary>
        /// 流月午月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD5 { get; set; }
        /// <summary>
        /// 流月未月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD6 { get; set; }
        /// <summary>
        /// 流月申月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD7 { get; set; }
        /// <summary>
        /// 流月酉月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD8 { get; set; }
        /// <summary>
        /// 流月戌月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD9 { get; set; }
        /// <summary>
        /// 流月亥月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD10 { get; set; }
        /// <summary>
        /// 流月子月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD11 { get; set; }
        /// <summary>
        /// 流月丑月十神第二個字
        /// </summary>
        public string LabelFlowMonthTenD12 { get; set; }

        #endregion

        //----------GMDK----------

        #region 基本
        /// <summary>
        /// 年月日時盤
        /// </summary>
        public string typeMode { get; set; }
        /// <summary>
        /// 陰/陽遁
        /// </summary>
        public string ddlYinYang { get; set; }
        /// <summary>
        /// 第幾局
        /// </summary>
        public string ddlBureauNumber { get; set; }
        /// <summary>
        /// 所求
        /// </summary>
        public string ddlAsk { get; set; }
        /// <summary>
        /// 旬
        /// </summary>
        public string LabelTenDay { get; set; }
        /// <summary>
        /// 符首
        /// </summary>
        public string LabelFuFirst { get; set; }
        /// <summary>
        /// 直使
        /// </summary>
        public string LabelZhiShi { get; set; }
        /// <summary>
        /// 直符
        /// </summary>
        public string LabelZhiFu { get; set; }

        /// <summary>
        /// 吉方
        /// </summary>
        public string LabelGoodPosition { get; set; }

        /// <summary>
        /// 吉方文字
        /// </summary>
        public string LabelGoodPositionText { get; set; }
        /// <summary>
        /// 所求備註
        /// </summary>
        public string LabelAskRemark { get; set; }

        #endregion

        #region 地盤

        /// <summary>
        /// 地盤一坎宮
        /// </summary>
        public string LabelDPlate1 { get; set; }
        /// <summary>
        /// 地盤二坤宮
        /// </summary>
        public string LabelDPlate2 { get; set; }
        /// <summary>
        /// 地盤三震宮
        /// </summary>
        public string LabelDPlate3 { get; set; }
        /// <summary>
        /// 地盤四巽宮
        /// </summary>
        public string LabelDPlate4 { get; set; }
        /// <summary>
        /// 地盤五中宮
        /// </summary>
        public string LabelDPlate5 { get; set; }
        /// <summary>
        /// 地盤六乾宮
        /// </summary>
        public string LabelDPlate6 { get; set; }
        /// <summary>
        /// 地盤七兌宮
        /// </summary>
        public string LabelDPlate7 { get; set; }
        /// <summary>
        /// 地盤八艮宮
        /// </summary>
        public string LabelDPlate8 { get; set; }
        /// <summary>
        /// 地盤九離宮
        /// </summary>
        public string LabelDPlate9 { get; set; }

        #endregion

        #region 天盤
        
        /// <summary>
        /// 天盤一坎宮
        /// </summary>
        public string LabelTPlate1 { get; set; }
        /// <summary>
        /// 天盤二坤宮
        /// </summary>
        public string LabelTPlate2 { get; set; }
        /// <summary>
        /// 天盤三震宮
        /// </summary>
        public string LabelTPlate3 { get; set; }
        /// <summary>
        /// 天盤四巽宮
        /// </summary>
        public string LabelTPlate4 { get; set; }
        /// <summary>
        /// 天盤五中宮
        /// </summary>
        public string LabelTPlate5 { get; set; }
        /// <summary>
        /// 天盤六乾宮
        /// </summary>
        public string LabelTPlate6 { get; set; }
        /// <summary>
        /// 天盤七兌宮
        /// </summary>
        public string LabelTPlate7 { get; set; }
        /// <summary>
        /// 天盤八艮宮
        /// </summary>
        public string LabelTPlate8 { get; set; }
        /// <summary>
        /// 天盤九離宮
        /// </summary>
        public string LabelTPlate9 { get; set; }

        #endregion

        #region 八門
        
        /// <summary>
        /// 八門一坎宮
        /// </summary>
        public string LabelEightDoor1 { get; set; }
        /// <summary>
        /// 八門二坤宮
        /// </summary>
        public string LabelEightDoor2 { get; set; }
        /// <summary>
        /// 八門三震宮
        /// </summary>
        public string LabelEightDoor3 { get; set; }
        /// <summary>
        /// 八門四巽宮
        /// </summary>
        public string LabelEightDoor4 { get; set; }
        /// <summary>
        /// 八門五中宮
        /// </summary>
        public string LabelEightDoor5 { get; set; }
        /// <summary>
        /// 八門六乾宮
        /// </summary>
        public string LabelEightDoor6 { get; set; }
        /// <summary>
        /// 八門七兌宮
        /// </summary>
        public string LabelEightDoor7 { get; set; }
        /// <summary>
        /// 八門八艮宮
        /// </summary>
        public string LabelEightDoor8 { get; set; }
        /// <summary>
        /// 八門九離宮
        /// </summary>
        public string LabelEightDoor9 { get; set; }

        #endregion

        #region 九星

        /// <summary>
        /// 九星一坎宮
        /// </summary>
        public string LabelNineStar1 { get; set; }
        /// <summary>
        /// 九星二坤宮
        /// </summary>
        public string LabelNineStar2 { get; set; }
        /// <summary>
        /// 九星三震宮
        /// </summary>
        public string LabelNineStar3 { get; set; }
        /// <summary>
        /// 九星四巽宮
        /// </summary>
        public string LabelNineStar4 { get; set; }
        /// <summary>
        /// 九星五中宮
        /// </summary>
        public string LabelNineStar5 { get; set; }
        /// <summary>
        /// 九星六乾宮
        /// </summary>
        public string LabelNineStar6 { get; set; }
        /// <summary>
        /// 九星七兌宮
        /// </summary>
        public string LabelNineStar7 { get; set; }
        /// <summary>
        /// 九星八艮宮
        /// </summary>
        public string LabelNineStar8 { get; set; }
        /// <summary>
        /// 九星九離宮
        /// </summary>
        public string LabelNineStar9 { get; set; }

        #endregion

        #region 八神
        
        /// <summary>
        /// 八神一坎宮
        /// </summary>
        public string LabelEightGod1 { get; set; }
        /// <summary>
        /// 八神二坤宮
        /// </summary>
        public string LabelEightGod2 { get; set; }
        /// <summary>
        /// 八神三震宮
        /// </summary>
        public string LabelEightGod3 { get; set; }
        /// <summary>
        /// 八神四巽宮
        /// </summary>
        public string LabelEightGod4 { get; set; }
        /// <summary>
        /// 八神六乾宮
        /// </summary>
        public string LabelEightGod6 { get; set; }
        /// <summary>
        /// 八神七兌宮
        /// </summary>
        public string LabelEightGod7 { get; set; }
        /// <summary>
        /// 八神八艮宮
        /// </summary>
        public string LabelEightGod8 { get; set; }
        /// <summary>
        /// 八神九離宮
        /// </summary>
        public string LabelEightGod9 { get; set; }

        #endregion

        #region 吉兇神

        public string LabelGMDKGoodGod1 { get; set; }
        public string LabelGMDKGoodGod2 { get; set; }
        public string LabelGMDKGoodGod3 { get; set; }
        public string LabelGMDKGoodGod4 { get; set; }
        public string LabelGMDKGoodGod6 { get; set; }
        public string LabelGMDKGoodGod7 { get; set; }
        public string LabelGMDKGoodGod8 { get; set; }
        public string LabelGMDKGoodGod9 { get; set; }
        public string LabelGMDKGoodGodOther { get; set; }

        public string LabelGMDKBadGod1 { get; set; }
        public string LabelGMDKBadGod2 { get; set; }
        public string LabelGMDKBadGod3 { get; set; }
        public string LabelGMDKBadGod4 { get; set; }
        public string LabelGMDKBadGod6 { get; set; }
        public string LabelGMDKBadGod7 { get; set; }
        public string LabelGMDKBadGod8 { get; set; }
        public string LabelGMDKBadGod9 { get; set; }
        public string LabelGMDKBadGodOther { get; set; }

        #endregion

        //----------PG----------

        #region 基本
        /// <summary>
        /// 本卦卦名
        /// </summary>
        public string LabelMainPG { get; set; }
        /// <summary>
        /// 本卦爻數
        /// </summary>
        public string LabelMainPGKey { get; set; }
        /// <summary>
        /// 化卦卦名
        /// </summary>
        public string LabelDetailPG { get; set; }
        /// <summary>
        /// 化卦爻數
        /// </summary>
        public string LabelDetailPGKey { get; set; }
        /// <summary>
        /// 是否有動爻
        /// </summary>
        public string IsAction { get; set; }
        /// <summary>
        /// 本卦宮位
        /// </summary>
        public string PGPlate { get; set; }
        /// <summary>
        /// 旺相
        /// </summary>
        public string PGWangXiang { get; set; }
        /// <summary>
        /// 月破
        /// </summary>
        public string PGYuePo { get; set; }
        /// <summary>
        /// 日沖
        /// </summary>
        public string PGRiChong { get; set; }
        /// <summary>
        /// 空亡
        /// </summary>
        public string PGKongWang { get; set; }
        /// <summary>
        /// 手/自動占卦
        /// </summary>
        public string hfIsAuto { get; set; }
        #endregion

        #region 本卦爻數
        /// <summary>
        /// 初爻爻數
        /// </summary>
        public string hfYu1 { get; set; }
        /// <summary>
        /// 二爻爻數
        /// </summary>
        public string hfYu2 { get; set; }
        /// <summary>
        /// 三爻爻數
        /// </summary>
        public string hfYu3 { get; set; }
        /// <summary>
        /// 四爻爻數
        /// </summary>
        public string hfYu4 { get; set; }
        /// <summary>
        /// 五爻爻數
        /// </summary>
        public string hfYu5 { get; set; }
        /// <summary>
        /// 上爻爻數
        /// </summary>
        public string hfYu6 { get; set; }
        /// <summary>
        /// 是否為手機版
        /// </summary>
        public string hfIsMobile { get; set; }
        #endregion

        #region 爻圖片
        /// <summary>
        /// 本卦初爻圖
        /// </summary>
        public string hfdivImg1 { get; set; }
        /// <summary>
        /// 本卦二爻圖
        /// </summary>
        public string hfdivImg2 { get; set; }
        /// <summary>
        /// 本卦三爻圖
        /// </summary>
        public string hfdivImg3 { get; set; }
        /// <summary>
        /// 本卦四爻圖
        /// </summary>
        public string hfdivImg4 { get; set; }
        /// <summary>
        /// 本卦五爻圖
        /// </summary>
        public string hfdivImg5 { get; set; }
        /// <summary>
        /// 本卦上爻圖
        /// </summary>
        public string hfdivImg6 { get; set; }

        /// <summary>
        /// 化卦初爻圖
        /// </summary>
        public string hfdivImg1_2 { get; set; }
        /// <summary>
        /// 化卦二爻圖
        /// </summary>
        public string hfdivImg2_2 { get; set; }
        /// <summary>
        /// 化卦三爻圖
        /// </summary>
        public string hfdivImg3_2 { get; set; }
        /// <summary>
        /// 化卦四爻圖
        /// </summary>
        public string hfdivImg4_2 { get; set; }
        /// <summary>
        /// 化卦五爻圖
        /// </summary>
        public string hfdivImg5_2 { get; set; }
        /// <summary>
        /// 化卦上爻圖
        /// </summary>
        public string hfdivImg6_2 { get; set; }
        #endregion

        #region 世應爻
        /// <summary>
        /// 初爻世應爻
        /// </summary>
        public string LabelShiYing1 { get; set; }
        /// <summary>
        /// 二爻世應爻
        /// </summary>
        public string LabelShiYing2 { get; set; }
        /// <summary>
        /// 三爻世應爻
        /// </summary>
        public string LabelShiYing3 { get; set; }
        /// <summary>
        /// 四爻世應爻
        /// </summary>
        public string LabelShiYing4 { get; set; }
        /// <summary>
        /// 五爻世應爻
        /// </summary>
        public string LabelShiYing5 { get; set; }
        /// <summary>
        /// 上爻世應爻
        /// </summary>
        public string LabelShiYing6 { get; set; }
        #endregion

        #region 卦的納甲
        /// <summary>
        /// 本卦初爻納甲
        /// </summary>
        public string LabelMainNG1 { get; set; }
        /// <summary>
        /// 本卦二爻納甲
        /// </summary>
        public string LabelMainNG2 { get; set; }
        /// <summary>
        /// 本卦三爻納甲
        /// </summary>
        public string LabelMainNG3 { get; set; }
        /// <summary>
        /// 本卦四爻納甲
        /// </summary>
        public string LabelMainNG4 { get; set; }
        /// <summary>
        /// 本卦五爻納甲
        /// </summary>
        public string LabelMainNG5 { get; set; }
        /// <summary>
        /// 本卦上爻納甲
        /// </summary>
        public string LabelMainNG6 { get; set; }

        /// <summary>
        /// 化卦初爻納甲
        /// </summary>
        public string LabelDetailNG1 { get; set; }
        /// <summary>
        /// 化卦二爻納甲
        /// </summary>
        public string LabelDetailNG2 { get; set; }
        /// <summary>
        /// 化卦三爻納甲
        /// </summary>
        public string LabelDetailNG3 { get; set; }
        /// <summary>
        /// 化卦四爻納甲
        /// </summary>
        public string LabelDetailNG4 { get; set; }
        /// <summary>
        /// 化卦五爻納甲
        /// </summary>
        public string LabelDetailNG5 { get; set; }
        /// <summary>
        /// 化卦上爻納甲
        /// </summary>
        public string LabelDetailNG6 { get; set; }
        #endregion

        #region 卦的六親
        /// <summary>
        /// 本卦初爻六親
        /// </summary>
        public string LabelMainLiuQin1 { get; set; }
        /// <summary>
        /// 本卦二爻六親
        /// </summary>
        public string LabelMainLiuQin2 { get; set; }
        /// <summary>
        /// 本卦三爻六親
        /// </summary>
        public string LabelMainLiuQin3 { get; set; }
        /// <summary>
        /// 本卦四爻六親
        /// </summary>
        public string LabelMainLiuQin4 { get; set; }
        /// <summary>
        /// 本卦五爻六親
        /// </summary>
        public string LabelMainLiuQin5 { get; set; }
        /// <summary>
        /// 本卦上爻六親
        /// </summary>
        public string LabelMainLiuQin6 { get; set; }

        /// <summary>
        /// 化卦初爻六親
        /// </summary>
        public string LabelDetailLiuQin1 { get; set; }
        /// <summary>
        /// 化卦二爻六親
        /// </summary>
        public string LabelDetailLiuQin2 { get; set; }
        /// <summary>
        /// 化卦三爻六親
        /// </summary>
        public string LabelDetailLiuQin3 { get; set; }
        /// <summary>
        /// 化卦四爻六親
        /// </summary>
        public string LabelDetailLiuQin4 { get; set; }
        /// <summary>
        /// 化卦五爻六親
        /// </summary>
        public string LabelDetailLiuQin5 { get; set; }
        /// <summary>
        /// 化卦上爻六親
        /// </summary>
        public string LabelDetailLiuQin6 { get; set; }
        #endregion

        #region 卦的六獸
        /// <summary>
        /// 本卦初爻六獸
        /// </summary>
        public string LabelMainLiuShou1 { get; set; }
        /// <summary>
        /// 本卦二爻六獸
        /// </summary>
        public string LabelMainLiuShou2 { get; set; }
        /// <summary>
        /// 本卦三爻六獸
        /// </summary>
        public string LabelMainLiuShou3 { get; set; }
        /// <summary>
        /// 本卦四爻六獸
        /// </summary>
        public string LabelMainLiuShou4 { get; set; }
        /// <summary>
        /// 本卦五爻六獸
        /// </summary>
        public string LabelMainLiuShou5 { get; set; }
        /// <summary>
        /// 本卦上爻六獸
        /// </summary>
        public string LabelMainLiuShou6 { get; set; }
        #endregion
    }
}