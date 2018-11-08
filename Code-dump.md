```##########################################################################################
#
# Copyright (c) 2009 The MadGraph5_aMC@NLO Development team and Contributors
#
# This file is a part of the MadGraph5_aMC@NLO project, an application which 
# automatically generates Feynman diagrams and matrix elements for arbitrary
# high-energy processes in the Standard Model and beyond.
#
# It is subject to the MadGraph5_aMC@NLO license which should accompany this 
# distribution.
#
# For more information, visit madgraph.phys.ucl.ac.be and amcatnlo.web.cern.ch
#
##########################################################################################
"""Implementation of NNLO type of currents."""

import os
import math

import madgraph.various.misc as misc

try:
    # First try to import this in the context of the exported currents
    import SubtractionCurrents.subtraction_current_implementations_utils as utils
    import SubtractionCurrents.QCD_local_currents as currents
except ImportError:
    # If not working, then it must be within MG5_aMC context:
    import madgraph.iolibs.template_files.\
                   subtraction.subtraction_current_implementations_utils as utils
    import madgraph.iolibs.template_files.\
                   subtraction.QCD_local_currents as currents

pjoin = os.path.join

CurrentImplementationError = utils.CurrentImplementationError

#=========================================================================================
# Auxiliary functions
#=========================================================================================

def kTdiff(i, j, zs, kTs):
    """Compute the difference vector (kTi/zi - kTj/zj)."""

    return kTs[i-1]/zs[i-1] - kTs[j-1]/zs[j-1]

def sij(i, j, zs, kTs, kTdiffij=None):
    """Compute the invariant mass sij from zs and kTs."""

    if kTdiffij: kTdiffij2 = kTdiffij.square()
    else: kTdiffij2 = kTdiff(i, j, zs, kTs).square()
    return -zs[i-1]*zs[j-1]*kTdiffij2

def tijk(zi, zj, sij, sik, sjk):

    return (2*(zi*sjk-zj*sik)+(zi-zj)*sij)/(zi+zj)

def t(i, j, k, zs, kTs, s_ij=None, s_ik=None, s_jk=None):
    """Compute the invariant t_{ij,k} from zs and kTs."""

    if not s_ij: s_ij = sij(i, j, zs, kTs)
    if not s_ik: s_ik = sij(i, k, zs, kTs)
    if not s_jk: s_jk = sij(j, k, zs, kTs)
    return tijk(zs[i-1],zs[j-1],s_ij,s_ik,s_jk)

#=========================================================================================
# NNLO final-collinear currents, containing the soft limits
#=========================================================================================

class QCD_final_collinear_0_QQxq(currents.QCDLocalCollinearCurrent):
    """Q Q~ q collinear tree-level current."""

    @classmethod
    def does_implement_this_current(cls, current, model):

        # Check the general properties common to NNLO QCD collinear tree-level currents
        init_vars = cls.common_does_implement_this_current(current, 4, 0)
        if init_vars is None: return None
        # Retrieve singular structure
        ss = current.get('singular_structure')
        # Check that there are 3 massless final state quarks or antiquarks
        if len(ss.legs) != 3: return None
        for leg in ss.legs:
            if not cls.is_massless(leg, model): return None
            if cls.is_initial(leg): return None
            if not cls.is_quark(leg, model): return None
        # Look for a quark/antiquark pair
        pair = None
        for i in range(len(ss.legs)):
            for j in range(i+1, len(ss.legs)):
                if cls.are_antiparticles(ss.legs[i], ss.legs[j]):
                    pair = (ss.legs[i], ss.legs[j])
                    continue
            if pair is not None: continue
        if pair is None: return None
        # Identify the remaining quark
        other_quarks = [leg for leg in ss.legs if leg not in pair]
        # Since leg numbers have been discarded, equal legs will not appear here
        # Thus if the quark species were the same, other_quarks = []
        if len(other_quarks) != 1: return None
        # The current is valid
        return init_vars

    @classmethod
    def get_sorted_children(cls, current, model):

        legs = current.get('singular_structure').legs
        if cls.are_antiparticles(legs[0], legs[1]):
            return (legs[0].n, legs[1].n, legs[2].n)
        elif cls.are_antiparticles(legs[0], legs[2]):
            return (legs[0].n, legs[2].n, legs[1].n)
        else:
            return (legs[1].n, legs[2].n, legs[0].n)

    def qq_soft_kernel(self, sir, sis, sik, skr, sks, srs):

        sk_rs = skr + sks
        si_rs = sir + sis
        return self.TR * (sir*sks + skr*sis - sik*srs) / (sk_rs*si_rs) / (srs**2)

    def qq_soft_kernel_pf(self, sir, sis, sik, skr, sks, srs):

        sk_rs = skr + sks
        si_rs = sir + sis
        return self.TR * (
            2 * (sir*sks + skr*sis - sik*srs) / (sk_rs+si_rs)
        ) / (si_rs * (srs**2))

    def qq_soft_kernel_noself(self, sir, sis, sik, skr, sks, srs):

        sk_rs = skr + sks
        si_rs = sir + sis
        return self.TR * (
            (sir*sks + skr*sis - sik*srs) / sk_rs
            - 2 * sir * sis / si_rs
        ) / (si_rs * (srs**2))

    def qq_soft_kernel_pf_noself(self, sir, sis, sik, skr, sks, srs):

        sk_rs = skr + sks
        si_rs = sir + sis
        skrs = sk_rs + srs
        sirs = si_rs + srs
        return 2 * self.TR * (
            (sir*sks + skr*sis - sik*srs) / (skrs+sirs)
            - sir * sis / sirs
        ) / (sirs * (srs**2))

    def qq_soft_kernel_new_pf(self, sir, sis, sik, skr, sks, srs):

        sk_rs = skr + sks
        si_rs = sir + sis
        skrs = sk_rs + srs
        sirs = si_rs + srs
        frac = skrs / (sirs + skrs)
        return frac * 4 * self.TR * (
            (sir*sks + skr*sis - sik*srs) / (sirs*sk_rs)
            - sir * sis / (sirs ** 2)
            - skr * sks / (sk_rs ** 2)
        ) / (srs ** 2)

    def QQxq_coll_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        t123 = tijk(z1, z2, s12, s13, s23)
        sqrbrk  = -(t123 ** 2)/(s12*s123)
        sqrbrk += (4*z3 + (z1-z2)**2) / (z1+z2)
        sqrbrk += z1 + z2 - s12/s123
        return sqrbrk / (s12*s123)

    def QQxq_C_1mS_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        term1 = -s123**(-2)
        term2 = (z1**2+z2**2)/(z1+z2)/(s12*s123)
        return 2*(term1+term2)

    def QQxq_CC_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        z1p = z1 / (z1+z2)
        return 2 * ((z1p - s13/s123)/s12)**2
        # s12_3 = s13+s23
        # t123mod = (2*(z1*s23 - z2*s13)+(z1-z2)*s12)/(z1+z2)
        # return - (t123mod / (s12*s123))**2
        # return 2 / (s12*(s13+s23)) * (1.-2*z1*z2/((z1+z2)**2)) * (1+z3**2)/(z1+z2)

    def QQxq_SO_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        s12_3 = s13+s23
        brk = z1*z2/(z1+z2) + ((z1*s23 - z2*s13)/(z1+z2))**2 / (s12*s12_3)
        pqg = (1+z3**2)/(z1+z2)
        # pqg = (1+z3**2)/(z1+z2)*(s123/s12_3)
        return 4 * (pqg-2*brk) / (s12*s12_3)

    def QQxq_SO_colorful_kernel(self, higher_PS_point, children, **opts):

        Q = opts['Q']
        z1 = opts['z1']
        z12 = opts['z12']
        p1 = higher_PS_point[children[0]]
        p2 = higher_PS_point[children[1]]
        p3 = higher_PS_point[children[2]]
        p12 = p1+p2
        s12 = p12.square()
        Q2 = Q.square()
        y12 = s12 / Q2
        y12_Q = 2*Q.dot(p12)/Q2
        a12 = 0.5 * (y12_Q - (y12_Q**2 - 4*y12)**0.5)
        p12hat = (p12 - a12*Q)/(1-a12)
        p3hat = p3 / (1-a12)
        s12hat_3hat = 2*p3hat.dot(p12hat)
        # y1_Q = 2*Q.dot(p1)/Q2
        # z1 = y1_Q / y12_Q
        # z12 = Q.dot(p12hat) / (Q.dot(p12hat+p3hat))
        zeta1 = z1 - y12/(a12*y12_Q)
        zeta2 = 1 - z1 - y12/(a12*y12_Q)
        y12hat_Q = 2*Q.dot(p12hat)/Q2
        zeta12 = y12 * (1-2*z1) / (a12 * y12hat_Q)
        kperp = zeta1 * p2 - zeta2 * p1 + zeta12 * p12hat
        misc.sprint(z1, z12, kperp)
        misc.sprint(z1*p2 - (1-z1)*p1)
        misc.sprint(p12hat.dot(kperp), Q.dot(kperp))
        k2 = kperp.square()
        sperp = 2*p3hat.dot(kperp)
        pqg = (1+(1-z12)**2) / z12
        brk = z12 - sperp**2/(k2*s12hat_3hat)
        return 4*(pqg - 2*z1*(1-z1) *brk) / (s12hat_3hat*s12)

    def QQxq_softcoll_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        s12_3 = s13+s23
        # t123mod = (z1*s23 - z2*s13)/(z1+z2)
        # sqrbrk  = -(t123mod ** 2)/(s12*s12_3)
        # sqrbrk += z3 / (z1+z2)
        # return 4*sqrbrk / (s12*s12_3)
        # brk = z3/(z1+z2) - ((s13**2)*z2+(s23**2)*z1)/(s12*s12_3*(z1+z2))
        # return 4*brk/(s12*s12_3)
        # brk = s13*s23 / s12_3
        # brk -= (z1*s23+z2*s13-z3*s12)/(z1+z2)
        # return 4*brk/((s12**2)*s12_3)
        brk = s13*s23 / s123
        brk -= (z1*s23+z2*s13-z3*s12)/(z1+z2)
        return 4*brk/((s12**2)*s123)

    def QQxq_purecoll_kernel(self, z1, z2, z3, s12, s13, s23, s123):

        zm = z1-z2
        zp = z1+z2
        zm_zp = zm/zp
        tmp  = -4 * zm_zp * (z1*s23 - z2*s13) / (zp*s12)
        tmp += (s123/s12) * (1 + zm_zp**2) * (zp - s12/s123)
        return tmp / s123**2

    def evaluate_kernel(self, zs, kTs, parent):

        # Retrieve the collinear variables and compute basic quantities
        z1, z2, z3 = zs
        s12 = sij(1, 2, zs, kTs)
        s13 = sij(1, 3, zs, kTs)
        s23 = sij(2, 3, zs, kTs)
        misc.sprint(s12,s13,s23)
        s123 = s12 + s13 + s23
        # Assemble kernel
        # Instantiate the structure of the result
        evaluation = utils.SubtractionCurrentEvaluation({
            'spin_correlations'  : [None],
            'color_correlations' : [None],
            'values'             : {}
        })
        ker = 0
        # ker += 2*self.QQxq_coll_kernel(z1, z2, z3, s12, s13, s23, s123)
        # ker -= self.QQxq_SO_kernel(z1, z2, z3, s12, s13, s23, s123)
        # ker -= self.QQxq_softcoll_kernel(z1, z2, z3, s12, s13, s23, s123)
        evaluation['values'][(0, 0)] = {'finite': 0.5*self.CF*self.TR*ker}
        return evaluation

    def evaluate_subtraction_current(
        self, current,
        higher_PS_point=None, lower_PS_point=None,
        leg_numbers_map=None, reduced_process=None, hel_config=None,
        Q=None, **opts ):

        if higher_PS_point is None or lower_PS_point is None:
            raise CurrentImplementationError(
                self.name() + " needs the phase-space points before and after mapping." )
        if leg_numbers_map is None:
            raise CurrentImplementationError(
                self.name() + " requires a leg numbers map, i.e. a momentum dictionary." )
        if reduced_process is None:
            raise CurrentImplementationError(
                self.name() + " requires a reduced_process.")
        if not hel_config is None:
            raise CurrentImplementationError(
                self.name() + " does not support helicity assignment." )
        if Q is None:
            raise CurrentImplementationError(
                self.name() + " requires the total mapping momentum Q." )

        # Retrieve alpha_s and mu_r
        model_param_dict = self.model.get('parameter_dict')
        alpha_s = model_param_dict['aS']
        mu_r = model_param_dict['MU_R']

        # Include the counterterm only in a part of the phase space
        children = self.get_sorted_children(current, self.model)
        parent = leg_numbers_map.inv[frozenset(children)]
        pC = sum(higher_PS_point[child] for child in children)
        if self.is_cut(Q=Q, pC=pC):
            return utils.SubtractionCurrentResult.zero(
                current=current, hel_config=hel_config)

        # Evaluate collinear subtracted kernel
        zs, kTs = self.variables(higher_PS_point, lower_PS_point[parent], children, Q=Q)
        pr = higher_PS_point[children[0]]
        ps = higher_PS_point[children[1]]
        pi = higher_PS_point[children[2]]
        qirs = lower_PS_point[parent]
        sir = 2*pi.dot(pr)
        sis = 2*pi.dot(ps)
        srs = 2*pr.dot(ps)
        evaluation = self.evaluate_kernel(zs, kTs, parent)
        ker = 0
        misc.sprint(srs,sir,sis)
        # ker += 2*self.QQxq_coll_kernel(zs[0], zs[1], zs[2], srs, sir, sis, sir+sis+srs)
        ker += 2*self.QQxq_C_1mS_kernel(zs[0], zs[1], zs[2], srs, sir, sis, sir+sis+srs)
        z1 = zs[0]/(zs[0]+zs[1])
        z12 = zs[0]+zs[1]
        # ker -= self.QQxq_SO_colorful_kernel(higher_PS_point, children, Q=Q, z1=z1, z12=z12)
        evaluation['values'][(0, 0)]['finite'] += 0.5*self.CF*self.TR*ker

        # Find all colored leg numbers except for the parent in the reduced process
        all_colored_parton_numbers = []
        for leg in reduced_process.get('legs'):
            if self.model.get_particle(leg.get('id')).get('color') == 1:
                continue
            all_colored_parton_numbers.append(leg.get('number'))

        color_correlation_index = 1
        # Now loop over the colored parton number pairs (parent, k)
        # and add the corresponding contributions to this current
        for k in all_colored_parton_numbers:
            # Write the eikonal for that pair
            # if k == parent:
            #     pk = pi
            # else:
            #     pk = higher_PS_point[k]
            if k == parent:
                continue
            pk = higher_PS_point[k]
            # pk = sum(higher_PS_point[child] for child in leg_numbers_map[k])
            qk = lower_PS_point[k]
            evaluation['color_correlations'].append(((parent, k),))
            sik = 2*pi.dot(pk)
            skr = 2*pk.dot(pr)
            sks = 2*pk.dot(ps)
            qq_eik = self.qq_soft_kernel_new_pf(sir, sis, sik, skr, sks, srs)
            evaluation['values'][(0, color_correlation_index)] = {'finite': qq_eik}
            color_correlation_index += 1

        # Add the normalization factors
        norm = (8. * math.pi * alpha_s) ** 2
        norm *= self.factor(Q=Q, pC=pC)
        for k in evaluation['values']:
            evaluation['values'][k]['finite'] *= norm

        # Construct and return result
        result = utils.SubtractionCurrentResult()
        result.add_result(
            evaluation,
            hel_config=hel_config,
            squared_orders=tuple(sorted(current.get('squared_orders').items())))
        return result
```